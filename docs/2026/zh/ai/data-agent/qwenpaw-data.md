# QwenPaw-Data

## 安装部署

部署仍依赖代码仓库指导，本文中只描述在部署过程中遇到的主要步骤和卡点

### 环境变量

创建 `.env` 填写环境变量，公共变量：

```ini
## python 包代理
UV_DEFAULT_INDEX=https://mirrors.aliyun.com/pypi/simple/

## neo4j
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=50b4027ef8d65baac3ea2aed203a24627c3475f5181b563753ee50f79283551e
NEO4J_DATABASE=neo4j
NEO4J_DATABASE_MCP=neo4j

## ai 大模型
OPENAI_API_KEY=xxx
OPENAI_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
LLM_MODEL=qwen3.7-max
EMBED_MODEL=text-embedding-v3
EMBED_DIM=1024
```

### 本地部署

本地部署，只能通过 `localhost`、`127.0.0.1` 访问，无需开启鉴权

```bash
## 初始化
export UV_DEFAULT_INDEX="https://mirrors.aliyun.com/pypi/simple/"
export NPM_REGISTRY="https://registry.npmmirror.com"

python3 scripts/init_local.py
```

脚本中会自动初始化部分环境变量到 `.env` 文件中，脚本添加的环境变量需作一点调整：

```ini
## 这里的内容是启动脚本自动添加的，一般无需手动添加或修改，除了 CORS_ALLOWED_ORIGINS
## 生成的配置只包含 localhost，需手动修改为
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,http://localhost:3100,http://127.0.0.1:3100
```

如果遇到了启动卡在 `Building dbt-core-experimental-parser==2.0.0rc1`，最后显示 `dbt_core_experimental_parser` 报错，可以手动安装：

> [!NOTE]
>
> 实际启动过程中，会需要多个版本的 dbt-core-experimental-parser，建议全都手动装一下
>
> * 2.0.0rc1
> * 2.0.8

```bash
## macos
## 使用 github 代理 下载文件
# v2.0.0-rc.1
curl -L -o dbt_core_experimental_parser-2.0.0rc1-py3-none-macosx_11_0_arm64.whl \
  https://gh-proxy.org/https://github.com/dbt-labs/dbt/releases/download/v2.0.0-rc.1/dbt_core_experimental_parser-2.0.0rc1-py3-none-macosx_11_0_arm64.whl
# v2.0.8
curl -L -o dbt_core_experimental_parser-2.0.8-py3-none-macosx_11_0_arm64.whl \
  https://gh-proxy.org/https://github.com/dbt-labs/dbt/releases/download/v2.0.8/dbt_core_experimental_parser-2.0.8-py3-none-macosx_11_0_arm64.whl

## 手动安装到项目目录
# v2.0.0-rc.1
uv pip install --python /path/to/QwenPaw-Data/packages/qwenpaw-data-context/.venv/bin/python \
  ./dbt_core_experimental_parser-2.0.0rc1-py3-none-macosx_11_0_arm64.whl
uv pip install --python /path/to/QwenPaw-Data/.venv/bin/python \
  ./dbt_core_experimental_parser-2.0.0rc1-py3-none-macosx_11_0_arm64.whl
# v2.0.8
uv pip install --python /path/to/QwenPaw-Data/packages/qwenpaw-data-context/.venv/bin/python \
  ./dbt_core_experimental_parser-2.0.8-py3-none-macosx_11_0_arm64.whl
uv pip install --python /path/to/QwenPaw-Data/.venv/bin/python \
  ./dbt_core_experimental_parser-2.0.8-py3-none-macosx_11_0_arm64.whl


## linux，需更换到 linux 版本
# v2.0.0-rc.1
curl -L -o dbt_core_experimental_parser-2.0.0rc1-py3-none-manylinux_2_28_aarch64.whl \
  https://gh-proxy.org/https://github.com/dbt-labs/dbt/releases/download/v2.0.0-rc.1/dbt_core_experimental_parser-2.0.0rc1-py3-none-manylinux_2_28_aarch64.whl
# v2.0.8
curl -L -o dbt_core_experimental_parser-2.0.8-py3-none-manylinux_2_28_aarch64.whl \
  https://gh-proxy.org/https://github.com/dbt-labs/dbt/releases/download/v2.0.8/dbt_core_experimental_parser-2.0.8-py3-none-manylinux_2_28_aarch64.whl
```

启动服务

```bash
## mac 部署，如果是 linux 需更换成 sh scripts/start.sh
UV_DEFAULT_INDEX="https://mirrors.aliyun.com/pypi/simple/" \
NPM_REGISTRY="https://registry.npmmirror.com" \
      bash scripts/start.sh
```

查看页面：

* chat。http://localhost:3100
* databridge。http://localhost:3000/data-source

### 服务器部署

服务器部署需分为 2 部分：

1. 启动。通过 `scripts/start.sh`
2. 初始化用户。通过 `scripts/setup_chat.sh`

#### 服务器启动

服务器部署，开启鉴权

在 `.env` 中增加如下配置：

```ini
# 必须：切换到多用户模式
QWENPAW_DATA_AUTH_MODE=multi-user
```

同样参考本地部署，先初始化

```bash
export UV_DEFAULT_INDEX="https://mirrors.aliyun.com/pypi/simple/"
export NPM_REGISTRY="https://registry.npmmirror.com"

# 初始化环境
python3 scripts/init_local.py
```

同样对初始化脚本新增的 `.env` 配置进行调整，`<my-ip>` 替换为服务器真实的 ip 地址

```ini
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,http://<my-ip>:3000,http://localhost:3100,http://127.0.0.1:3100,http://<my-ip>:3100

QWENPAW_DATA_FRONTEND_ALLOWED_HOSTS=<my-ip>
QWENPAW_DATA_DOCKER_HOST_ALIAS=<my-ip>
QWENPAW_DATA_MCP_ALLOWED_HOSTS=<my-ip>,<my-ip>:*
# 自定义一串长长的配置
QWENPAW_DATA_API_TOKEN=lkaeulae7ahstqgbka15egb65afvdbghdssjajhdywehdxnks8276456ehbdxbshshg

CONTEXT_HOST=0.0.0.0
FRONTEND_HOST=0.0.0.0
VITE_AUTH_URL=http://<my-ip>:8088 
VITE_AUTH_FRONTEND_URL=http://<my-ip>:3000
VITE_DEFAULT_APP_URL=http://<my-ip>:3000
VITE_CONTEXT_FRONTEND_URL=http://<my-ip>:3000
VITE_HOST_FRONTEND_URL=http://<my-ip>:3100
```

修改 `scripts/start.sh` 脚本使 `FRONTEND_HOST` 生效：

```bash
    exec env QWENPAW_DATA_DIRECT_SERVICES=1 QWENPAW_DATA_HOST_API_BASE_URL="http://localhost:${host_api_port}" \
      QWENPAW_DATA_AUTH_URL="${auth_origin}" \
      SERVICE_BASE_URL="${QWENPAW_DATA_CM_BASE_URL:-http://localhost:${context_port}}" \
      "${host_frontend_root}/node_modules/.bin/vite" \
        ## --host "127.0.0.1" \ 删除这一行，使用下面代替
        --host "${FRONTEND_HOST:-127.0.0.1}" \
        --port "${host_frontend_port}" \
        --strictPort
        
  auth_api_args=(
    -m uvicorn
    qwenpaw_data_auth.server:app
    ## --host 127.0.0.1 删除这一行，使用下面代替
    --host "${FRONTEND_HOST:-127.0.0.1}"
    --port "${auth_port}"
  )
```

修改 `scripts/start_context.sh` 脚本使 `FRONTEND_HOST` 生效：

```bash
  printf ' %q' \
    "${vite_bin}" \
    ## --host "127.0.0.1" \ 删除这一行，使用下面代替
    --host "${FRONTEND_HOST:-127.0.0.1}" \
    --port "${frontend_port}" \
    --strictPort
  printf ')\n'
  
    exec env VITE_API_BASE_URL="" SERVICE_BASE_URL="${context_url}" \
      "${vite_bin}" \
        ## --host "127.0.0.1" \ 删除这一行，使用下面代替
        --host "${FRONTEND_HOST:-127.0.0.1}" \
        --port "${frontend_port}" \
        --strictPort
```

修改 `packages/qwenpaw-data-console/frontend/vite.config.ts` 修复一个路由问题：

```typescript
export default defineConfig(({ mode }): UserConfig => {
  const embed = mode === 'embed';
  const repoRoot = path.resolve(__dirname, '../../..');
  let outputDirectory = path.resolve(__dirname, 'dist');
  const directServices = process.env.QWENPAW_DATA_DIRECT_SERVICES === '1';
  const directProxy: Record<string, ProxyOptions> = {};
  if (directServices) {
    const authTarget = process.env.QWENPAW_DATA_AUTH_URL || 'http://127.0.0.1:8088';
    const contextTarget = process.env.SERVICE_BASE_URL || 'http://127.0.0.1:8765';
    for (const namespace of ['auth', 'platform', 'users', 'roles', 'workspaces', 'tenants', 'access-requests']) {
      directProxy[`/api/${namespace}`] = { target: authTarget, changeOrigin: true };
    }
    directProxy['/cm-api'] = { target: contextTarget, changeOrigin: true, rewrite: (value) => value.replace(/^\/cm-api/, '/api') };
    directProxy['/cm-web'] = { target: contextTarget, changeOrigin: true, rewrite: (value) => value.replace(/^\/cm-web/, '/web') };
    // 新增下面一行
    directProxy['/api/system/model-config'] = { target: contextTarget, changeOrigin: true };
    directProxy['/api'] = { target: process.env.QWENPAW_DATA_HOST_API_BASE_URL || 'http://127.0.0.1:8089', changeOrigin: true };
  }
```

##### systemctl 启动

```bash
touch /etc/systemd/system/qwenpaw-data.service
# 添加如下内容

[Unit]
Description=QwenPaw Data services
After=network.target docker.service
Requires=docker.service

[Service]
Type=simple
WorkingDirectory=/path/to/QwenPaw-Data
Environment=HOME=/root
Environment=PATH=/root/.local/share/mise/installs/node/24.22.3/bin:/root/.local/bin:/root/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
Environment=NPM=/root/.local/share/mise/installs/node/24.22.3/bin/npm
Environment=UV=/root/.local/bin/uv
Environment=UV_DEFAULT_INDEX=https://mirrors.aliyun.com/pypi/simple/
Environment=NPM_REGISTRY=https://registry.npmmirror.com
ExecStart=/bin/bash /path/to/QwenPaw-Data/scripts/start.sh
Restart=on-failure
RestartSec=5
KillMode=mixed
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target


systemctl daemon-reload
systemctl enable --now qwenpaw-data
systemctl status qwenpaw-data
systemctl stop qwenpaw-data
systemctl start qwenpaw-data
systemctl restart qwenpaw-data
journalctl -u qwenpaw-data -f
```

#### 初始化用户

```bash
# 初始化用户，一次性执行即可
UV_DEFAULT_INDEX="https://mirrors.aliyun.com/pypi/simple/" \
NPM_REGISTRY="https://registry.npmmirror.com" \
      sh scripts/setup_chat.sh
```

注册用户。在开启多用户时，脚本会初始化管理员账号，账号信息在 `.env.chat-setup/credentials/` 目录中，`scripts/setup_chat.sh` 脚本输出的日志中会提示这个信息。用户需自行在日志中的目录中查找管理员用户名密码：

```
.env.chat-setup
├── credentials
│   ├── account-acme-admin.password
│   ├── account-alice.password
│   └── platform-platform_admin.password
└── state.env
```

登录页面：

* 租户管理
  * 地址：http://localhost:3000/platform/login
  * 用户名：platform_admin
  * 密码：查看文件中的密码
* chat
  * 地址：http://localhost:3000/login
  * 用户名：acme-admin
  * 密码：查看文件中的密码
* databridge。同样先登录，登录后可以通过 http://localhost:3000/data-source 查看
  * 地址：http://localhost:3000/login
  * 用户名：acme-admin
  * 密码：查看文件中的密码

## 清除数据重新初始化

1. 清除根目录数据。删除 `~/.qwenpaw-data`
2. 清除db数据存储。删除 `/path/to/QwenPaw-Data/qwenpaw-xx.db`
3. 清除neo4j数据存储。
   1. 删除 `/path/to/QwenPaw-Data/data`。multi-user 模式下多次启动需删除这里，因为会为每个 workspace 启动一个 neo4j 实例并分配新的密码
   2. 删除 neo4j docker 实例
      1. 查找 neo4j docker 容器。`docker ps`。一般应该是有 2 个（初始化用户后会拉起一个新的）
      2. 停止容器。`docker stop <CONTAINER_ID1> <CONTAINER_ID2>`
      3. 删除容器。`docker rm <CONTAINER_ID1> <CONTAINER_ID2>`。最后一定是删除，不能只停留在停止
4. 视情况删除 venv。删除 `/path/to/QwenPaw-Data/.venv` 和 `/path/to/QwenPaw-Data/packages/qwenpaw-data-context/.venv`

## 参考链接

* [QwenPaw-Data](https://github.com/agentscope-ai/QwenPaw-Data)