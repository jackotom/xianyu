# 本机部署记录

## 入口

- 项目路径：`/Users/buzhi/Documents/text/github/download/xianyu-auto-reply`
- GitHub 仓库：`https://github.com/jackotom/xianyu`
- 前端入口：`http://127.0.0.1:9000`
- 后端健康检查：`http://127.0.0.1:8089/health`
- WebSocket 健康检查：`http://127.0.0.1:8090/health`
- 调度服务健康检查：`http://127.0.0.1:8091/health`

## 本机运行

- 启动：`docker compose -f docker-compose.deploy.yml up -d`
- 查看状态：`docker ps --filter name=xianyu --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'`
- 停止：`docker compose -f docker-compose.deploy.yml down`

## 本机改动

- `docker-compose.deploy.yml` 和 `deploy.sh` 已覆盖前端容器健康检查为 `http://127.0.0.1/`。
- 原镜像内置健康检查访问 `localhost` 时优先解析到 IPv6，nginx 只响应 IPv4，导致页面可访问但容器显示 unhealthy。
- 本机部署已关闭远程官方广告、公告、弹窗公告拉取。
- 前端容器挂载 `./frontend/dist`，本机前端改动通过 `npm run build` 后重建 `frontend` 容器生效。
- 仪表盘广告区、广告申请/广告管理入口、设置页广告配置和登录页底部推广已移除。

## 安全边界

- `.env` 留在项目本地，不把其中的密钥、密码、令牌写入长期记忆。
