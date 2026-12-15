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