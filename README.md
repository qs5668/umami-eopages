<p align="center">
  <img src="https://content.umami.is/website/images/umami-logo.png" alt="Umami Logo" width="100">
</p>

<h1 align="center">Umami for EdgeOne Pages</h1>

<p align="center">
  <i>Umami 是一个简单、快速、注重隐私的 Google Analytics 替代方案。本仓库适配了 EdgeOne Pages 平台。</i>
</p>

<p align="center">
  <a href="https://github.com/umami-software/umami/releases"><img src="https://img.shields.io/github/release/umami-software/umami.svg" alt="GitHub Release" /></a>
  <a href="https://github.com/afoim/umami-edgeonepages/blob/main/LICENSE"><img src="https://img.shields.io/github/license/afoim/umami-edgeonepages.svg" alt="MIT License" /></a>
  <a href="https://edgeone.ai/">EdgeOne Pages</a>
</p>

---

## 📋 简介

本仓库是基于 [Umami v3.3.1](https://github.com/umami-software/umami) 适配 [EdgeOne Pages](https://edgeone.ai/) 平台的版本。

### 主要改动

- **EdgeOne Pages 兼容**：修复了 EdgeOne Pages 运行时环境下 POST 请求体丢失的问题
- **性能监控**：新增 Web Vitals 性能指标收集（TTFB、FCP、LCP、CLS、INP）
- **安全增强**：Token 绑定密码哈希，密码更改后自动失效旧 Token
- **会话链接**：新增会话与用户关联功能

### 已知问题修复

| Issue | 描述 | 修复方式 |
|-------|------|----------|
| POST 请求体丢失 | EdgeOne Pages 自 2025-12-21 起，Node.js/Next.js 运行时适配器更新导致 POST 请求体丢失 | 自动检测并尝试从查询参数重建请求体 |
| 数据膨胀 10x | POST→GET  workaround 导致重复数据 | 优化数据处理逻辑，避免重复记录 |
| 登录 API 400 错误 | POST 请求体丢失导致登录失败 | 使用 `parseRequest` 统一处理请求解析 |

---

## 🚀 部署到 EdgeOne Pages

### 前置要求

- EdgeOne Pages 账号
- PostgreSQL 数据库（推荐使用腾讯云数据库）
- Node.js 18.18+

### 部署步骤

1. **克隆仓库**

```bash
git clone https://github.com/afoim/umami-edgeonepages.git
cd umami-edgeonepages
```

2. **安装依赖**

```bash
pnpm install
```

3. **配置环境变量**

创建 `.env` 文件：

```bash
DATABASE_URL=postgresql://username:password@host:5432/dbname
HASH_SALT=your-random-salt-string
```

4. **构建项目**

```bash
pnpm run build
```

5. **部署到 EdgeOne Pages**

将构建产物部署到 EdgeOne Pages 平台，参考 [EdgeOne Pages 文档](https://edgeone.ai/document/1461320296080257024)。

---

## 🛠 本地开发

### 环境要求

- Node.js 18.18+
- PostgreSQL v12.14+

### 启动开发服务器

```bash
pnpm run dev
```

访问 `http://localhost:3000`，默认账号：`admin`，默认密码：`umami`。

---

## 🔧 配置说明

### 环境变量

| 变量名 | 说明 | 必填 |
|--------|------|------|
| `DATABASE_URL` | PostgreSQL 数据库连接地址 | 是 |
| `HASH_SALT` | 哈希盐值，用于加密 | 是 |
| `CLICKHOUSE_URL` | ClickHouse 连接地址（可选） | 否 |
| `REDIS_URL` | Redis 连接地址（可选） | 否 |
| `CLOUD_MODE` | 云模式开关 | 否 |
| `PRIVATE_MODE` | 私有模式 | 否 |
| `DISABLE_TELEMETRY` | 禁用遥测 | 否 |

---

## 📊 追踪代码

在网站中嵌入追踪脚本：

```html
<script
  defer
  src="https://your-domain.com/umami.js"
  data-website-id="your-website-id"
  data-host-url="https://your-domain.com"
></script>
```

---

## 🔄 版本更新

本仓库基于 Umami v3.3.1 版本，后续会持续跟进官方更新。

更新步骤：

```bash
git pull
pnpm install
pnpm run build
```

---

## 🐳 Docker 部署

```bash
docker pull docker.umami.is/umami-software/umami:latest
docker compose up -d
```

---

## 📝 License

[MIT License](https://github.com/afoim/umami-edgeonepages/blob/main/LICENSE)

---

## 🔗 相关链接

- [Umami 官方网站](https://umami.is)
- [Umami 官方文档](https://umami.is/docs/)
- [Umami GitHub](https://github.com/umami-software/umami)
- [EdgeOne Pages 文档](https://edgeone.ai/document/1461320296080257024)
