# kjfx/vpn Release `linux` 页面内容归档

- 来源链接: https://github.com/kjfx/vpn/releases/tag/linux
- 抓取时间: 2026-02-28
- 归档方式: 基于页面可见文本进行结构化整理（页面部分区域在未登录/异常状态下显示 `Uh oh!`，如 Assets 列表未完整展开）

## 页面标题

Linux科学上网教程，shellclash linux使用教程，Debian/Ubuntu安装clash linux server vpn

## 仓库与发布信息

- 仓库: `kjfx/vpn`
- 标签: `linux`
- 发布者: `kjfx`
- 页面显示发布时间: `12 Sep 10:25`（年份未在正文明确展示）
- 页面显示: 自该 release 起，`main` 分支有 `5 commits`
- 提交: `ec67406`
- 签名状态: `Verified`
- GPG Key ID: `B5690EEEBB952194`

## 发布正文（整理）

### 1. 教程主题

Linux 科学上网教程，支持 Clash 和 V2ray，推荐 ShellCrash。

视频教程：
- https://youtu.be/1d-HT_xF94w

### 2. SSH 工具下载

- FinalShell 下载: `kjfx.lanzoui.com`
- 备用下载: `www.hostbuf.com`

### 3. 安装环境（Debian/Ubuntu）

```bash
sudo apt update
sudo apt install bzip2 tar
sudo apt-get install curl
```

### 4. 安装 ShellCrash

先切换 root：

```bash
sudo -i
```

主安装源：

```bash
export url='https://fastly.jsdelivr.net/gh/juewuy/ShellCrash@master' && wget -q --no-check-certificate -O /tmp/install.sh $url/install.sh  && bash /tmp/install.sh && source /etc/profile &> /dev/null
```

备用安装源：

```bash
export url='https://gh.jwsc.eu.org/master' && bash -c "$(curl -kfsSl $url/install.sh)" && source /etc/profile &> /dev/null
```

### 5. 放行端口

```bash
iptables -I INPUT -p tcp --dport 9999 -j ACCEPT
```

Clash 管理地址示例（将 IP 替换为你的服务器 IP）：
- http://192.168.1.1:9999/ui

### 6. 连通性测试

```bash
curl google.com
```

### 7. 测速

```bash
sudo apt install speedtest-cli
speedtest
```

### 8. 常见问题（SSH 22 端口拒绝）

报错示例：
- `ssh: connect to host <IP> port 22: Connection refused`

建议安装 SSH 服务：

Debian/Ubuntu：
```bash
sudo apt-get install openssh-server
```

CentOS/RHEL：
```bash
sudo yum install openssh-server
```

### 9. 备注

- 教程命令主要面向 Ubuntu/Debian。
- CentOS 或其他系统需替换对应命令。
- 文中说明 ShellCrash 安装源是通用的。

## 页面异常与缺失项

- 页面显示 `Assets 2`，但抓取时资产列表加载失败（`Uh oh! There was an error while loading.`）。
- 对比（Compare）区域也显示加载异常。

## 原始页面中可见的外部链接（去重后）

- https://github.com/kjfx/vpn/releases/tag/linux
- https://youtu.be/1d-HT_xF94w
- https://kjfx.lanzoui.com
- https://www.hostbuf.com
- https://fastly.jsdelivr.net/gh/juewuy/ShellCrash@master
- https://gh.jwsc.eu.org/master
- http://192.168.1.1:9999/ui
