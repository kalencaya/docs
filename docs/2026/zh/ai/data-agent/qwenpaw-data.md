# QwenPaw-Data



## 安装部署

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

#### 本地部署

本地部署，只能通过 `localhost`、`127.0.0.1` 访问，无需开启鉴权

```bash
## 初始化
export UV_DEFAULT_INDEX="https://mirrors.aliyun.com/pypi/simple/"
export NPM_REGISTRY="https://registry.npmmirror.com"

python3 scripts/init_local.py
```

脚本中会自动初始化部分环境变量到 `.env` 文件中，一般内容如下：

```ini
## 这里的内容是启动脚本自动添加的，一般无需手动添加或修改，除了 CORS_ALLOWED_ORIGINS
QWENPAW_DATA_AUTH_SECRET=58253d5f0951be371c5b1921c1c3092afa86d15710c096e1ce77ba41919d41e0
QWENPAW_DATA_PLATFORM_BOOTSTRAP_TOKEN=9ee34150c4ce84c72a4b497e91718a023c46894c93e6ea10443e9a0cdf0ebe6f
QWENPAW_DATA_DB_URL=sqlite+aiosqlite:////Users/mac/Documents/repository/github/QwenPaw-Data/qwenpaw_data.db
QWENPAW_DATA_SERVICE_SECRET=b44c19e8eba058101ea028d07addb5cf84edc56a463fb7eb005dc124ef7db9fe
QWENPAW_DATA_AUTH_URL=http://localhost:8088
QWENPAW_DATA_CM_BASE_URL=http://localhost:8765
QWENPAW_DATA_HOST_BASE_URL=http://localhost:8089
QWENPAW_DATA_ENV=development
## 生成的配置只包含 localhost，需手动修改为
## CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,http://localhost:3100,http://127.0.0.1:3100
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3100
VITE_AUTH_URL=http://localhost:8088
VITE_AUTH_FRONTEND_URL=http://localhost:3000
VITE_DEFAULT_APP_URL=http://localhost:3000
VITE_CONTEXT_FRONTEND_URL=http://localhost:3000
VITE_HOST_FRONTEND_URL=http://localhost:3100
QWENPAW_DATA_WORKSPACE_DATA_ROOT=/Users/mac/Documents/repository/github/QwenPaw-Data/data/workspaces
QWENPAW_DATA_WORKSPACE_SECRET_ROOT=/Users/mac/Documents/repository/github/QwenPaw-Data/data/workspaces/.secrets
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

#### 服务器部署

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

同样对初始化脚本新增的 `.env` 配置进行调整：

```ini
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,http://<my-ip>:3000,http://localhost:3100,http://127.0.0.1:3100,http://<my-ip>:3100
# QWENPAW_DATA_CORS_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,http://localhost:3100,http://127.0.0.1:3100
# QWENPAW_DATA_CORS_ALLOW_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,http://localhost:3100,http://127.0.0.1:3100
QWENPAW_DATA_FRONTEND_ALLOWED_HOSTS=<my-ip>
QWENPAW_DATA_API_TOKEN=lkaeulae7ahstqgbka15egb65afvdbghdssjajhdywehdxnks8276456ehbdxbshshg

FRONTEND_HOST=0.0.0.0
# 注释此配置
# VITE_AUTH_URL=http://localhost:8088 
VITE_AUTH_FRONTEND_URL=http://<my-ip>:3000
VITE_DEFAULT_APP_URL=http://<my-ip>:3000
VITE_CONTEXT_FRONTEND_URL=http://<my-ip>:3000
VITE_HOST_FRONTEND_URL=http://<my-ip>:3100
```

修改 `scripts/start.sh` 脚本：

```bash
    exec env QWENPAW_DATA_DIRECT_SERVICES=1 QWENPAW_DATA_HOST_API_BASE_URL="http://localhost:${host_api_port}" \
      QWENPAW_DATA_AUTH_URL="${auth_origin}" \
      SERVICE_BASE_URL="${QWENPAW_DATA_CM_BASE_URL:-http://localhost:${context_port}}" \
      "${host_frontend_root}/node_modules/.bin/vite" \
        ## --host "127.0.0.1" \
        --host "${FRONTEND_HOST:-127.0.0.1}" \
        --port "${host_frontend_port}" \
        --strictPort
```

修改 `scripts/start_context.sh` 脚本：

```bash
  printf ' %q' \
    "${vite_bin}" \
    ## --host "127.0.0.1" \
    --host "${FRONTEND_HOST:-127.0.0.1}" \
    --port "${frontend_port}" \
    --strictPort
  printf ')\n'
  
    exec env VITE_API_BASE_URL="" SERVICE_BASE_URL="${context_url}" \
      "${vite_bin}" \
        ## --host "127.0.0.1" \
        --host "${FRONTEND_HOST:-127.0.0.1}" \
        --port "${frontend_port}" \
        --strictPort
```

启动

```bash
# 启动
UV_DEFAULT_INDEX="https://mirrors.aliyun.com/pypi/simple/" \
NPM_REGISTRY="https://registry.npmmirror.com" \
      bash scripts/setup_chat.sh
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
2. 清除数据存储。删除 `/path/to/QwenPaw-Data/qwenpaw-xx.db`
3. 视情况删除 venv。删除 `/path/to/QwenPaw-Data/.venv` 和 `/path/to/QwenPaw-Data/packages/qwenpaw-data-context/.venv`

## 参考链接

* [QwenPaw-Data](https://github.com/agentscope-ai/QwenPaw-Data)