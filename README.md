# Snow-Sealed Boat 下载与安装

本仓库提供 Snow-Sealed Boat 的公开安装脚本和发布产物。当前版本为 **v2.8.1**；Linux 安装脚本会读取最新正式 Release，后续发布时安装的是当时的最新版本。

## Linux 一键安装（x86_64）

需要 Linux x86_64、systemd、curl 和 unzip；请先阅读脚本并确认其内容，再以 root 权限执行。默认安装到 /opt/easytier。


a) 查看安装脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/Snow-SealedBoat/Snow-Sealed_Boat-downloads/main/script/install.sh -o /tmp/snow-sealed-boat-install.sh
less /tmp/snow-sealed-boat-install.sh
```

b) 安装最新版本：

```bash
sudo bash /tmp/snow-sealed-boat-install.sh install
```

更新已有安装：

```bash
sudo bash /tmp/snow-sealed-boat-install.sh update
```

其他选项可运行 bash /tmp/snow-sealed-boat-install.sh help。安装和更新需要访问 GitHub；脚本不固定版本，指定版本可从 [v2.8.1 Release](https://github.com/Snow-SealedBoat/Snow-Sealed_Boat-downloads/releases/tag/v2.8.1) 下载 Linux 压缩包并手动安装。

## Windows 与校验

在同一 Release 下载 Windows GUI 安装程序或命令行压缩包。SHA256SUMS 提供下载文件的 SHA-256 值。组网节点应使用兼容的 Snow-Sealed Boat 版本；本 fork 与上游 EasyTier 的密钥派生协议不兼容。
