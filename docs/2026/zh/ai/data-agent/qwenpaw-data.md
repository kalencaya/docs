# QwenPaw-Data



## 安装部署

根据 README 中的部署流程从源码启动。

如果遇到了 `dbt_core_experimental_parser` 报错，可以手动安装：

```bash
## macos
## 使用 github 代理 下载文件
curl -L -o dbt_core_experimental_parser-2.0.8-py3-none-macosx_11_0_arm64.whl \
  https://gh-proxy.org/https://github.com/dbt-labs/dbt/releases/download/v2.0.8/dbt_core_experimental_parser-2.0.8-py3-none-macosx_11_0_arm64.whl

## 手动安装到项目目录
uv pip install --python /path/to/QwenPaw-Data/packages/qwenpaw-data-context/.venv/bin/python \
  ./dbt_core_experimental_parser-2.0.8-py3-none-macosx_11_0_arm64.whl
  
  
## linux
curl -L -o dbt_core_experimental_parser-2.0.8-py3-none-manylinux_2_28_x86_64.whl \
  https://gh-proxy.org/https://github.com/dbt-labs/dbt/releases/download/v2.0.8/dbt_core_experimental_parser-2.0.8-py3-none-manylinux_2_28_x86_64.whl

curl -L -o dbt_core_experimental_parser-2.0.8-py3-none-manylinux_2_28_x86_64.whl \
  https://gh-proxy.org/https://github.com/dbt-labs/dbt/releases/download/v2.0.8/dbt_core_experimental_parser-2.0.8-py3-none-manylinux_2_28_x86_64.whl
```

## 完整部署

全部服务：

```bash
QWENPAW_DATA_PYTHON="$PWD/.venv/bin/python" \
UV_DEFAULT_INDEX="https://mirrors.aliyun.com/pypi/simple/" \
NPM_REGISTRY="https://registry.npmmirror.com" \
      bash scripts/start.sh
```

新打开窗口，初始化 chat：

```bash
bash scripts/setup_chat.sh
```



## 参考链接

* [QwenPaw-Data](https://github.com/agentscope-ai/QwenPaw-Data)