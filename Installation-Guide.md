# 安装指南 (Installation Guide)

我们强烈推荐使用 Docker Compose 进行部署，这是最简单、最可靠的方式。

## 1. 事前准备 (Prerequisites)

在开始之前，请确保您已准备好以下资源：

- **一台 Linux 服务器**: 拥有公网 IP，推荐使用 Ubuntu 20.04+ 或 CentOS 7+。
- **一个域名**: 并已将其 A 记录指向您服务器的公网 IP。
- **Docker 环境**: 服务器上已安装 `Docker` 和 `Docker Compose`。
- **Git**: 服务器上已安装 `git`。

## 2. 部署后端与面板 (Server Deployment)

通过以下步骤，您可以在几分钟内启动 HermesPanel 的所有后端服务。

**第一步：克隆项目仓库**
```bash
git clone https://github.com/Hermes-Panel/HermesPanel.git
cd HermesPanel