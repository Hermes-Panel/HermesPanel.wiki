您好，非常感谢您提供的截图！

您已经成功创建了 Installation Guide 页面，并且内容已经粘贴进去了，做得非常好！

您可能注意到，截图中的页面内容与我提供的 Markdown 文本在格式上有一些细微的差异（例如，标题字体、列表样式等），并且似乎缺少了第三步（申请证书）和第四步（启动服务）的内容。

这通常是因为从某些编辑器（比如我这里的聊天界面）复制 Markdown 文本并粘贴到 GitHub 的编辑器时，可能会丢失一些格式或未能完整复制。

为了确保您的 Wiki 页面完美无缺，我将重新提供 Installation Guide 的内容。这一次，我会使用代码块来包裹它，这样可以确保您复制时不会有任何格式丢失。

第二页：Installation Guide (安装指南) - 修正版

页面标题: Installation Guide

页面内容:
请您点击页面右上角的 "Edit" 按钮，进入编辑模式。然后，删除现有的所有内容，并将下面代码块中的全部内容复制并粘贴进去。

code
Markdown
download
content_copy
expand_less

# 安装指南 (Installation Guide)

我们强烈推荐使用 Docker Compose 进行部署，这是最简单、最可靠的方式。

## 1. 事前准备 (Prerequisites)

在开始之前，请确保您已准备好以下资源：

- **一台 Linux 服务器**: 拥有公网 IP，推荐使用 Ubuntu 20.04+ 或 CentOS 7+。
- **一个域名**: 例如 `your-domain.com`。并确保您已为此域名创建了 **两条** A 记录，都指向您服务器的公网 IP：
  - `your-domain.com`
  - `grpc.your-domain.com`
- **Docker 环境**: 服务器上已安装 `Docker` 和 `Docker Compose`。
- **Git**: 服务器上已安装 `git`。
- **Certbot**: 服务器上已安装 `certbot`，用于申请 SSL 证书。

## 2. 部署后端与面板 (Server Deployment)

通过以下步骤，您可以在几分钟内启动 HermesPanel 的所有后端服务。

### 第一步：克隆项目仓库
通过 SSH 登录您的服务器，并执行以下命令：
```bash
git clone https://github.com/Hermes-Panel/HermesPanel.git
cd HermesPanel
```

### 第二步：创建并编辑配置文件
项目使用 `.env` 文件来管理所有敏感配置。请从模板文件复制一份：
```bash
cp .env.example .env
```
然后，使用您喜欢的文本编辑器（如 `nano` 或 `vim`）打开并编辑 `.env` 文件：
```bash
nano .env
```
请务必填写 `NGINX_HOST` (您的主域名)、数据库密码和安全密钥。详细说明请参阅 **[[Configuration | 配置详解]]** 页面。

### 第三步：申请 SSL 证书
HermesPanel 依赖 `certbot` 来实现 HTTPS。请运行 `certbot` 为您的主域名和 `grpc` 子域名申请**一张包含两个域名**的证书。

- **如果您的服务器 80 端口未被占用**，可以使用 standalone 模式：
  ```bash
  # 将 your-domain.com 和 your.email@example.com 替换为您的真实信息
  sudo certbot certonly --standalone \
    -d your-domain.com \
    -d grpc.your-domain.com \
    --email your.email@example.com --agree-tos -n
  ```
- **如果 80 端口已被占用**，请先启动 Nginx (`docker-compose up -d nginx`)，然后使用 webroot 模式。

### 第四步：构建并启动服务
在项目根目录下，运行以下命令：
```bash
docker-compose up -d --build
```
这个命令会根据源代码**本地构建**后-端和前端的 Docker 镜像，并以后台模式启动所有服务。首次构建可能需要几分钟时间。

### 第五步：验证
服务启动后，在浏览器中访问 `https://您的主域名`。如果能看到 HermesPanel 的登录界面，说明后端和面板已部署成功！

## 3. 安装 Agent 节点 (Agent Installation)

在您需要进行流量转发的服务器上，需要安装 Hermes Agent。

1.  **登录 HermesPanel 面板**。
2.  进入 **“节点管理”** 页面，点击 **“添加服务器”**。
3.  填写服务器信息后，在列表中找到该服务器，点击操作列的 **“安装”** 按钮。
4.  面板会弹出一个**一键安装命令**。
5.  复制这条命令，并以 `root` 或有 `sudo` 权限的用户身份，在您的目标服务器上执行。

安装脚本会自动完成下载、配置、安装系统信任证书及启动服务的全部过程。稍后，您应该能在面板上看到该节点变为“在线”状态。
下一步操作

请按照上述说明，编辑您现有的 Installation Guide 页面。

用上面提供的修正版内容完全替换掉页面中的旧内容。

点击 "Save Page"。

保存后，您再刷新页面，应该就能看到一个格式完美、内容完整的安装指南了。

完成后，请告诉我，我们再继续创建第三页 Configuration | 配置详解。