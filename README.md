# Email Worker

基于 Cloudflare Workers 的邮件收发管理系统。通过 Cloudflare Email Routing 接收邮件，存储到 KV，并提供 Web 界面查看与管理。

## 功能

- 接收邮件并解析 MIME（支持 multipart、base64、quoted-printable）
- 多字符集解码（UTF-8 / GBK / Big5 / Shift-JIS / EUC-JP / EUC-KR 等）
- Web 界面：邮件列表、详情查看（纯文本 / HTML）、原始源码查看
- 密码登录保护，支持在线修改密码
- 邮件筛选（按发件域名、收件人）、分页、批量删除
- 已读 / 未读标记，全部标记已读
- JSON API：API Key 鉴权、分页搜索、单封详情、已读状态、删除与统计
- 多语言支持（简体中文 / 繁體中文 / English），自动检测浏览器语言，可手动切换
- 响应式设计，移动端适配

## 前置条件

- [Node.js](https://nodejs.org/) 18+
- Cloudflare 账号
- 已配置 Cloudflare Email Routing 的域名

## 快速开始

```bash
# 安装依赖
npm install

# 创建 KV 命名空间
npx wrangler kv namespace create EMAILS
# 将返回的 id 填入 wrangler.toml

# 设置 Cookie Secret（建议使用随机字符串）
npx wrangler secret put COOKIE_SECRET

# 本地开发
npm run dev

# 部署
npm run deploy
```

## 配置

### wrangler.toml

| 字段 | 说明 |
|------|------|
| `id` | KV 命名空间 ID，通过 `wrangler kv namespace create` 获取 |
| `PASSWORD` | 初始登录密码，部署后建议通过设置页面修改 |

### 环境变量 / Secrets

| 名称 | 必填 | 说明 |
|------|------|------|
| `PASSWORD` | 是 | 初始登录密码（明文，用于首次登录） |
| `COOKIE_SECRET` | 建议设置 | Cookie 签名密钥，建议设为随机字符串 |

> 首次登录后，密码的 SHA-256 哈希会存储到 KV 中。通过 Web 设置页面修改密码时，更新的是 KV 中的哈希值，不影响 `PASSWORD` 变量。

## API 使用

登录 Web 管理界面后，点击顶部的 `</>` 图标进入 **API 接口** 页面（或直接访问 `/api-docs`）。在该页面可以创建、查看和撤销 API Key。

> API Key 只在创建时显示一次，请立即复制并妥善保存。密钥以 SHA-256 哈希形式存储在 KV 中，不保存明文。

### 鉴权

外部请求使用 Bearer Token 鉴权：

```http
Authorization: Bearer ew_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

也支持以下请求头：

```http
X-API-Key: ew_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

同源浏览器请求也可以直接复用登录 Cookie。API 已开启 CORS，支持跨域调用和 `OPTIONS` 预检。

### 接口列表

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/v1/emails` | 邮件列表，支持分页、搜索、未读筛选 |
| `GET` | `/api/v1/emails/:id` | 获取单封邮件完整内容 |
| `PATCH` | `/api/v1/emails/:id` | 更新已读状态，Body：`{"read": true}` |
| `DELETE` | `/api/v1/emails/:id` | 删除单封邮件 |
| `POST` | `/api/v1/emails/batch-delete` | 批量删除，Body：`{"ids": ["1", "2"]}` |
| `POST` | `/api/v1/emails/batch-read` | 批量更新已读状态，Body：`{"ids": ["1", "2"], "read": true}` |
| `POST` | `/api/v1/emails/batch-unfilter` | 批量移出过滤，Body：`{"ids": ["1", "2"], "unfiltered": true}` |
| `POST` | `/api/v1/emails/clear-filtered` | 删除过滤信箱中的全部邮件 |
| `POST` | `/api/v1/emails/read-all` | 全部标为已读 |
| `GET` | `/api/v1/stats` | 获取邮件统计信息 |
| `GET` | `/api/v1/blacklist` | 获取黑名单规则及被过滤邮件数 |
| `POST` | `/api/v1/blacklist` | 新增规则，Body：`{"action":"filter","conditions":[{"field":"from_domain","op":"contains","value":"spam.com"}]}` |
| `PUT` | `/api/v1/blacklist/:id` | 替换规则条件或处理方式 |
| `DELETE` | `/api/v1/blacklist/:id` | 删除规则 |

黑名单条件字段：`from_domain`、`from_name`、`from_email`、`to_domain`、`to_name`、`to_email`、`subject`；操作符：`contains`、`equals`。同一条规则的多个条件需要全部满足才会命中。`action` 支持 `filter`（默认，保留邮件但不在收件箱显示）和 `discard`（投递时直接丢弃，不写入 KV）。

邮件列表查询参数：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `page` | `1` | 页码 |
| `limit` | `20` | 每页数量，范围 `1-100` |
| `q` | - | 搜索发件人、收件人、主题 |
| `unread` | - | `true` 仅未读，`false` 仅已读 |
| `from` | - | 按发件人筛选 |
| `to` | - | 按收件人筛选 |
| `includeFiltered` | `false` | 是否包含被黑名单排除的邮件 |
| `onlyFiltered` | `false` | 仅返回被 `filter` 规则排除的邮件 |

### 调用示例

```bash
curl -H "Authorization: Bearer $EMAIL_API_KEY" \
  "https://your-worker.example.com/api/v1/emails?page=1&limit=20&unread=true"
```

```javascript
const res = await fetch("https://your-worker.example.com/api/v1/emails?limit=10", {
  headers: { Authorization: `Bearer ${process.env.EMAIL_API_KEY}` }
});
const { ok, data, pagination, error } = await res.json();
```

### 响应格式

成功：

```json
{
  "ok": true,
  "data": [],
  "pagination": { "page": 1, "limit": 20, "total": 0, "totalPages": 1, "hasMore": false }
}
```

失败：

```json
{
  "ok": false,
  "error": { "code": "unauthorized", "message": "A valid API key or session is required" }
}
```

常见状态码：`400` 参数错误、`401` 未授权、`404` 资源不存在、`405` 方法不允许、`413` 请求体过大。

## 配置 Email Routing

在 Cloudflare Dashboard 中：

1. 进入 **Email** > **Email Routing**
2. 添加路由规则，将目标地址指向部署的 Worker
3. 确认域名的 MX 记录已正确配置

## 项目结构

```
email-worker/
├── src/
│   └── index.js    # Worker 主代码（邮件处理 + Web UI）
├── wrangler.toml   # Wrangler 配置
├── package.json
└── .gitignore
```

## 技术栈

- **Cloudflare Workers** — 无服务器运行时
- **Cloudflare KV** — 邮件存储
- **Cloudflare Email Routing** — 邮件接收
- 前端使用 Font Awesome + Google Fonts，零构建、内联在 Worker 中

## License

GPL-3.0 license
