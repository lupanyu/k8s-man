# K8s Man Platform

多集群 Kubernetes 管理平台，Go 后端 + Vue 3 前端。

## 功能

- 多集群 kubeconfig 接入（加密存储）
- 内置账号 + 钉钉 OAuth2 登录
- 四角色 RBAC：管理员、运维、开发、测试
- Deployment / ConfigMap 管理与变更历史对比
- 操作审计日志

## 快速开始

### 依赖

- Go 1.22+
- Node.js 20+
- PostgreSQL 16（或使用 Docker Compose）

### 启动数据库

```bash
cd deploy
docker compose up -d postgres
```

### 启动后端

```bash
cd backend
cp .env.example .env   # 可选
go mod tidy
go run ./cmd/server
```

默认管理员：`admin` / `admin123`

### 启动前端

```bash
cd web
npm install
npm run dev
```

访问 http://localhost:5173

### 一键启动（含后端）

```bash
cd deploy
docker compose up -d
```

## 环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| SERVER_PORT | API 端口 | 8080 |
| DATABASE_URL | PostgreSQL 连接串 | localhost k8sman |
| JWT_SECRET | JWT 签名密钥 | - |
| ENCRYPTION_KEY | kubeconfig 加密密钥（32 字符） | - |
| ADMIN_USERNAME | 初始管理员用户名 | admin |
| ADMIN_PASSWORD | 初始管理员密码 | admin123 |
| DINGTALK_APP_KEY | 钉钉 AppKey | - |
| DINGTALK_APP_SECRET | 钉钉 AppSecret | - |
| DINGTALK_REDIRECT_URI | 钉钉回调地址 | - |
| FRONTEND_URL | 前端地址（OAuth 回调） | http://localhost:5173 |
| CORS_ORIGINS | 允许的跨域来源 | http://localhost:5173 |

## API

健康检查：`GET /health`

API 前缀：`/api/v1`

## 项目结构

```
k8s-man/
├── backend/     Go API 服务
├── web/         Vue 3 前端
└── deploy/      Docker Compose
```
# k8s-man
