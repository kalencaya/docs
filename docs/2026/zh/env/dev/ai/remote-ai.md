# 远端 AI



## 环境

切换用户。**claude code 只能运行在非 root 账号**

```bash
sudo useradd -m -s /bin/bash agent-user
echo "agent-user:123456" | sudo chpasswd
sudo chown -R agent-user:agent-user /home/agent-user
# 切换到 agent-user，后续所有操作都在 agent-user 账号下
su - agent-user
```

通过 [mise](../language/mise.md) 安装如下环境，mise 也安装在 `agent-user` 用户下

```bash
# 安装 node
mise use --global node@24.23.0
node -v
# 配置 npm 镜像源
npm config set registry https://registry.npmmirror.com
npm config get registry

# 安装 java
mise use --global java@21
java -version

# 安装 maven
mise use --global maven@3.9.16
mvn -v
# 阿里云代理配置在 mise 的全局配置中。失败了，大模型给的是错的
mvn help:effective-settings

# 安装 python
mise use --global python@3.12
python --version
```

## Agent

安装 agent

* claude code。`npm install -g @anthropic-ai/claude-code`
* codex。`npm install -g @openai/codex`

## 模型网关

### magpie

直接安装，通过代理下载 release

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --mirror https://gh-proxy.com/
```

本地 ssh 配置端口转发，打开 magpie web 页面进行模型配置，以 [tabby](https://tabby.sh/) 为例：

![ssh-port-forward](./images/ssh-port-forward.png)

启动 magpie web 页面配置 agent，打开 `magpie web` 显示的链接，本地电脑通过 ssh 端口转发可以访问 linux 上的页面，确保 magpie 无法从外界访问，环境只留在本地

```bash
magpie web
```

启动 magpie 网关

```bash
magpie daemon install
```



## T3 Code

```bash
## 配置代理
export T3CODE_RELEASE_BASE_URL=https://gh-proxy.com/https://github.com/pingdotgg/t3code/releases/download
export T3CODE_TELEMETRY_ENABLED=false

## npm 方式安装
npm install -g t3@0.1.13
t3 service install
```

为了开启外部连接，配置 systemd：

```bash
# 创建配置目录
mkdir -p ~/.config/systemd/user/t3code.service.d

# 写入 Host 配置
cat > ~/.config/systemd/user/t3code.service.d/override.conf <<'EOF'
[Service]
Environment=T3CODE_HOST=0.0.0.0
Environment=T3CODE_TELEMETRY_ENABLED=false

EOF

# 重新加载并重启服务
systemctl --user daemon-reload
systemctl --user restart t3code

# 验证配置
systemctl --user show t3code -p Environment
t3 service status

# 远程连接
t3 pair
```

## Orca

[orca](https://github.com/stablyai/orca) 是一个桌面应用，在 linux 上以 server 形式运行，不启动桌面窗口，并通过手机端或其他电脑桌面端访问 orca server。

下载后先安装 xvfb。orca 在 linux 检测缺少 `DISPLAY` 时会启动 xvfb，需预先安装 xvfb，具体安装命令可让大模型提供：

```bash
sudo dnf install xorg-x11-server-Xvfb jq -y
```

下载客户端：

```bash
mkdir orca && cd orca && wget https://gh-proxy.com/https://github.com/stablyai/orca/releases/latest/download/orca-linux.AppImage

chmod +x orca-linux.AppImage
```

尝试启动，验证环境：

```bash
LIBGL_ALWAYS_SOFTWARE=1 ./orca-linux.AppImage serve --port 6768
```

如果出现报错，错误信息说明缺少依赖或文件，则需要补足依赖，直到能够正常启动

在腾讯云 opencloudos 上需安装如下依赖：

```bash
yum install -y libgbm alsa-lib
```

### systemd 

确定能够正常启动后，配置 systemd。

`--pairing-address` 替换为可供外界连接的公网ip。

```bash
mkdir -p ~/.config/systemd/user && touch ~/.config/systemd/user/orca-serve.service

cat > ~/.config/systemd/user/orca-serve.service <<'EOF'
[Unit]
Description=Orca runtime server
After=network-online.target
Wants=network-online.target
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
Type=simple
WorkingDirectory=/home/agent-user/orca
Environment=LIBGL_ALWAYS_SOFTWARE=1
ExecStart=/home/agent-user/orca/orca-linux.AppImage serve --port 6768 --pairing-address <my-open-ip>
StandardOutput=journal
StandardError=journal
KillMode=mixed
Restart=on-failure
RestartPreventExitStatus=1
RestartSec=10

[Install]
WantedBy=default.target

EOF
```

启动

```bash
systemctl --user daemon-reload
systemctl --user enable --now orca-serve.service
systemctl --user disable orca-serve.service
systemctl --user start orca-serve.service
systemctl --user stop orca-serve.service
systemctl --user restart orca-serve.service
systemctl --user status orca-serve.service
```

启动遇到问题，可查看日志

```bash
journalctl -u orca-serve.service -f

journalctl --user -xeu orca-serve.service
```

orca 在 linux 上的命令为 `orca-ide`。配对：

```bash
## 生成桌面客户端配对链接
orca-ide pair --address <my-open-ip>
## 生成手机客户端配对链接
orca-ide pair --address <my-open-ip> --mobile
```

初始化 orca 环境

```bash
# 添加 agent
## 查看已安装的 agent。orca 会自动检测已安装的 agent，orca 无需操作
orca-ide agent installed
# 添加 skill
## 添加指定 skill
orca-ide skills install --skill orca-cli --skill orchestration --skill orca-computer-use
## 添加所有 skill
orca-ide skills install --all --dry-run                   # 只打印将执行的命令
```

