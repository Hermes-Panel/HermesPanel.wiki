# 问题排查与常见问题 (Troubleshooting & FAQ)

在这里，我们汇总了用户在使用 HermesPanel 过程中最常遇到的问题及其解决方案。

### Q1: Agent 启动失败，日志显示 `certificate signed by unknown authority`?

**A:** 这个错误意味着 Agent 不信任您的后端服务器出示的 TLS 证书。

- **原因 1: Cloudflare 代理 (最常见)**: 请登录您的 Cloudflare DNS 设置，确保用于 Agent 连接的**gRPC 子域名**（例如 `grpc.your-domain.com`）的代理状态是**“仅限 DNS”（灰色云朵）**，而不是“已代理”（橙色云朵）。主域名可以保持橙色云朵以保护 Web 面板。

- **原因 2: CA 证书不匹配**: 请确保您在 Agent 服务器上放置的 `/etc/hermes/ca.pem` 文件，与您 Nginx 使用的证书的签发机构 (CA) 是一致的。最可靠的方法是，将您后端服务器上 `/etc/letsencrypt/live/your-domain.com/chain.pem` 的内容，用作所有 Agent 的 `ca.pem` 文件内容。

### Q2: Nginx 或后端容器启动失败，日志显示 `host not found in upstream "backend"`?

**A:** 这个错误意味着 Nginx 容器无法在 Docker 网络中找到名为 `backend` 的服务。

- **原因**: `docker-compose.yml` 文件中，后端 Go 服务的**顶级服务名**不是 `backend`。请检查您的 `docker-compose.yml`，确保 `services:` 下面的键名是 `backend:`，并且 `nginx` (或 `frontend`) 服务与 `backend` 服务在同一个 `networks` 下。

### Q3: 后端容器启动失败，日志显示 `open certs/cert.pem: no such file or directory`?

**A:** 这个错误表明您的后端 Go 程序被配置为需要加载 TLS 证书，但您没有在 `docker-compose.yml` 中将证书文件挂载给它。

- **解决方案**: 在我们的推荐架构中，TLS 终端由 Nginx 统一处理。请检查您的 `docker-compose.yml`，确保**没有**将 `CERT_PATH` 和 `KEY_PATH` 环境变量传递给 `backend` 服务。如果您是自定义的部署，请确保将证书文件正确挂载到了 `backend` 容器内，或者修改 Go 代码使其在没有证书时也能以非 TLS 模式启动。

### Q4: 规则列表中的“转发路径”显示“未设置”，但我明明配置了？

**A:** 这个问题是由于前端展示逻辑使用了旧的数据字段。

- **解决方案**: 这通常意味着您需要更新您的前端镜像。请拉取项目最新的代码，重新构建 `frontend` 镜像并重启服务：
  ```bash
  git pull
  docker-compose up -d --build frontend
  ```

### Q5: Agent 安装时，命令行报错 `syntax error near unexpected token` 并显示 HTML 代码？

**A:** 这意味着 `curl` 命令没有下载到 `install.sh` 脚本，而是下载了一个 HTML 页面。

- **原因 1: Cloudflare WAF/机器人检测**: 您的主域名开启了“小黄云”代理，Cloudflare 的安全功能（如 WAF、机器人模式）可能会拦截来自数据中心 IP 的 `curl` 请求，并返回一个 HTML 验证页面。
- **解决方案**: 登录 Cloudflare，为路径 `/install.sh` 创建一个**页面规则 (Page Rule)**，将**“安全级别 (Security Level)”**设置为**“实质上为关闭 (Essentially Off)”**，并将**“缓存级别 (Cache Level)”**设置为**“绕过 (Bypass)”**。

- **原因 2: Nginx 配置错误**: 您的 Nginx 配置可能没有正确处理 `/install.sh` 的请求，而是将其回退到了 SPA 的 `index.html`。请确保您的 Nginx 配置中有一个专用的 `location = /install.sh { ... }` 块。

### Q6: 如何备份和恢复我的数据？

**A:** HermesPanel 的所有核心数据（用户、规则、服务器等）都存储在数据库中。

1.  **数据库数据**: 最重要的数据是 `docker-compose.yml` 中定义的 `mysql_data` 这个 Docker 卷。您应该定期备份这个卷所在的主机目录（通常是 `/var/lib/docker/volumes/your-project-name_mysql_data/_data`）。恢复时，只需将备份文件放回原处，然后重启服务即可。
2.  **配置文件**: 同时，请务必备份您的 `.env` 文件，其中包含了所有密钥和密码。
3.  **证书文件**: `/etc/letsencrypt` 目录也需要备份，否则在服务器迁移后需要重新申请证书。