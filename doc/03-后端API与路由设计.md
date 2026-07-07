# 后端 API 与路由设计

> **负责人：马灵钰** | 文件：`hotstream/server.py` (541 行) + `api/index.py` (146 行)

---

## 1. 架构概览

```
┌──────────────────────────────────────────────────────┐
│                    前端 (ui/*.html)                    │
└──────────┬───────────────────────────────┬───────────┘
           │ fetch()                       │ 静态文件
┌──────────▼───────────────────────────────▼───────────┐
│              HotStreamRequestHandler                   │
│              (SimpleHTTPRequestHandler)                │
│                                                       │
│  do_GET:                     do_POST:                 │
│  ├── /api/hot-topics         ├── /api/generate-copy   │
│  ├── /api/proxy-image        ├── /api/prompts         │
│  ├── /api/settings           ├── /api/analyze-video   │
│  ├── /api/drafts             ├── /api/settings        │
│  ├── /api/drafts/<id>        ├── /api/drafts          │
│  ├── /api/history            ├── /api/history         │
│  └── /* → 静态文件            └── 404                  │
└──────────────────────────────────────────────────────┘
```

### 双入口设计

| 入口 | 文件 | 用途 |
|---|---|---|
| 本地开发 | `hotstream/server.py` → `main.py` | `ThreadingHTTPServer` 多线程服务 |
| Vercel 生产 | `api/index.py` | `BaseHTTPRequestHandler` serverless |

两个入口共享同一套 `build_*_response()` 函数，通过导入复用。

---

## 2. API 完整参考

### 2.1 热点抓取

```http
GET /api/hot-topics?source=toutiao&limit=20
GET /api/hot-topics?source=bilibili&limit=20&sort=traffic_desc
GET /api/hot-topics?source=bilibili&keyword=草原&category=travel&sort=traffic_desc
```

**支持的 source 参数**：`toutiao`（今日头条）、`zhihu`（知乎）、`xiaohongshu`（小红书）、`bilibili`（B站）

**响应格式**：
```json
{
  "success": true,
  "source": "今日头条",
  "source_key": "toutiao",
  "updated_at": "2026-07-07T...",
  "topics": [
    {
      "rank": 1,
      "title": "热点标题",
      "url": "https://...",
      "hot_value": 12345678,
      "label": "补充信息",
      "source": "今日头条"
    }
  ]
}
```

**B站视频额外字段**：`bvid`, `aid`, `cover`, `desc`, `duration`, `category_name`, `owner`, `metrics`

### 2.2 文案生成

```http
POST /api/generate-copy
Content-Type: application/json

{
  "topic": {"title": "...", "source": "...", ...},
  "brief": "适合小红书/公众号开头",
  "api_key": "sk-...",
  "global_prompt": "...",
  "temporary_prompt": "...",
  "qwen_analysis": {...},
  "source_images": [...]
}
```

**并发优化**：文案生成和图片抓取使用 `ThreadPoolExecutor(max_workers=2)` 并行执行。

### 2.3 视频分析

```http
POST /api/analyze-video
Content-Type: application/json

{
  "topic": {"title": "...", "cover": "...", "bvid": "..."},
  "api_key": "sk-..."
}
```

### 2.4 提示词管理

```http
POST /api/prompts
Content-Type: application/json

{"topic": {"title": "..."}, "brief": "...", "qwen_analysis": {...}}
```

### 2.5 持久化 API

```http
# 设置
GET  /api/settings         → 加载 DeepSeek/Qwen API Key + 全局提示词
POST /api/settings         → 保存设置（UPSERT）

# 草稿
GET    /api/drafts         → 草稿列表（按更新时间倒序）
GET    /api/drafts/<id>    → 单个草稿
POST   /api/drafts         → 创建草稿
PUT    /api/drafts/<id>    → 更新草稿
DELETE /api/drafts/<id>    → 删除草稿

# 历史
GET  /api/history          → 历史记录列表（最近 50 条）
POST /api/history          → 记录生成历史
```

### 2.6 图片代理

```http
GET /api/proxy-image?url=https://example.com/image.jpg
```

**用途**：解决 Canvas 导出长图时的跨域问题。服务端转发图片请求，添加浏览器 UA 和 Referer 头。

---

## 3. 核心设计模式

### 3.1 响应构建函数模式

每个 API 端点对应一个纯函数，返回 `(status_code, headers_dict, body_bytes)` 三元组：

```python
def build_hot_topics_response(limit, source, keyword, category, sort):
    """返回 (int, dict, bytes) 三元组"""
    try:
        topics = fetch_hot_topics(source_key, ...)
        body = _json_bytes({"success": True, "topics": topics, ...})
        return 200, headers, body
    except Exception as exc:
        body = _json_bytes({"success": False, "error": str(exc), ...})
        return 502, headers, body
```

**优点**：纯函数易测试、handler 层极薄、本地/Vercel 双入口零重复代码。

### 3.2 数据源别名归一化

```python
def _normalize_source(source: str) -> str:
    aliases = {
        "今日头条": "toutiao", "知乎": "zhihu",
        "小红书": "xiaohongshu", "xhs": "xiaohongshu",
        "bilibili": "bilibili", "b站": "bilibili", ...
    }
    return aliases.get(normalized, normalized)
```

### 3.3 安全文件名生成

```python
def _safe_filename(value: str) -> str:
    safe = re.sub(r"[^0-9A-Za-z一-鿿_-]+", "-", value).strip("-")
    return (safe or "hotstream-copy")[:48]
```

---

## 4. Vercel 部署配置

```json
{
  "version": 2,
  "rewrites": [
    { "source": "/api/(.*)", "destination": "/api/index.py" },
    { "source": "/(.*)", "destination": "/api/index.py" }
  ]
}
```

所有请求统一进入 `api/index.py`，由 handler 内部根据 `urlparse` 分发。静态文件通过 `_serve_static()` 方法从 `ui/` 目录读取，包含路径穿越安全检查。

---

## 5. 错误处理策略

| 场景 | HTTP 状态码 | 处理方式 |
|---|---|---|
| JSON 解析失败 | 400 | 返回 `{"success": false, "error": "请求 JSON 格式不正确"}` |
| 缺少必填参数 | 400 | 返回具体缺少的字段说明 |
| API Key 未填写 | 400 | 提示用户在高级设置中填写 |
| AI 服务调用失败 | 502 | 捕获 HTTPError/URLError，返回具体错误信息 |
| 数据库连接失败 | 502 | 捕获 psycopg2 异常 |
| 未知路由 | 404 | 返回标准错误格式 |
| 图片不是 image 类型 | 415 | 返回 "远程资源不是 image 图片内容" |
