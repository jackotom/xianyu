# 闲鱼自动回复管理系统

这是一个本地部署的闲鱼自动化管理项目，包含账号管理、在线聊天、关键词回复、AI 回复、订单管理、自动发货、商品发布、素材库、发布日志和数据统计等功能。

当前版本已移除广告位、推广入口、公众号引流页、赞赏入口、广告后台接口和远程广告拉取逻辑。

## 本地启动

```bash
cp .env.example .env
# 修改 .env 里的默认密码
docker compose -f docker-compose.deploy.yml up -d
```

默认访问地址：

```text
http://127.0.0.1:9000
```

首次登录默认账号：

```text
admin / admin123
```

## 说明

- 不要提交 `.env`、数据库、日志、缓存、会话文件和本地构建产物。
- 生产环境请修改默认密码，并按需配置 MySQL、Redis、SMTP、AI、代理和支付参数。
- 本地部署记录见 `docs/local-deployment.md`。
