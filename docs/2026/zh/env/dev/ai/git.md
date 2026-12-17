# Git

## 安装 git

```bash
yum install -y git curl dpkg

curl -fsSL https://cli.github.com/packages/rpm/gh-cli.repo | sudo tee /etc/yum.repos.d/github-cli.repo

yum install -y gh

gh --version

gh auth login

git config --global user.name "kalencaya" 
git config --global user.email "1942460489@qq.com" 
```

## gh-proxy 代理

```bash
# 单次请求
git -c url."https://gh-proxy.com/https://github.com/".insteadOf="https://github.com/" \
  fetch --progress -v origin main

# 长期配置
git config url."https://gh-proxy.com/https://github.com/".insteadOf "https://github.com/"
# 取消配置
git config --unset url."https://gh-proxy.com/https://github.com/".insteadOf
```

