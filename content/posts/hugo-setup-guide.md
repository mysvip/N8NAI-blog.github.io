+++
date = '2025-11-10T14:30:40+08:00'
draft = false
title = 'Hugo博客搭建完全指南'
tags = ['Hugo', '教程', 'GitHub Pages']
+++

# Hugo博客搭建完全指南

## 什么是 Hugo？

Hugo 是一个用 Go 语言编写的开源静态网站生成器，以其极快的构建速度和灵活性而闻名。与其他静态网站生成器相比，Hugo 可以在几秒钟内生成一个包含数千页的网站。

## 安装 Hugo

### Windows 系统

在 Windows 上，你可以使用 Scoop 或 Chocolatey 包管理器安装 Hugo：

```bash
# 使用 Scoop 安装
sudo scoop install hugo-extended

# 或使用 Chocolatey 安装
choco install hugo-extended -y
```

### macOS 系统

在 macOS 上，可以使用 Homebrew 安装：

```bash
brew install hugo
```

### Linux 系统

在 Linux 上，可以使用包管理器安装：

```bash
# Debian/Ubuntu
sudo apt-get install hugo

# Fedora
sudo dnf install hugo
```

## 创建新的 Hugo 站点

安装完成后，使用以下命令创建新的 Hugo 站点：

```bash
hugo new site my-blog -f yml
cd my-blog
```

## 选择和安装主题

Hugo 有丰富的主题可供选择。在本文中，我们使用 Stack 主题：

```bash
# 作为子模块安装主题
git submodule add --depth=1 https://github.com/CaiJimmy/hugo-theme-stack.git themes/hugo-theme-stack
```

## 配置站点

编辑 `hugo.toml` 文件，设置基本信息和主题：

```toml
baseURL = 'https://yourusername.github.io/'
languageCode = 'zh-cn'
title = '你的博客标题'
theme = 'hugo-theme-stack'

# 搜索功能配置
[outputs]
home = ['HTML', 'RSS', 'JSON']
```

## 创建文章

使用 Hugo 命令创建新文章：

```bash
hugo new posts/my-first-post.md
```

然后编辑生成的 Markdown 文件，添加文章内容。

## 本地预览

启动本地开发服务器，实时预览网站：

```bash
hugo server -D
```

访问 `http://localhost:1313/` 查看网站。

## 部署到 GitHub Pages

### 方法一：使用 GitHub Actions

1. 创建一个名为 `.github/workflows/gh-pages.yml` 的文件
2. 添加以下内容：

```yaml
name: Deploy Hugo site to Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          submodules: true
          fetch-depth: 0
      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v2
        with:
          hugo-version: 'latest'
          extended: true
      - name: Build
        run: hugo --minify
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
```

### 方法二：手动部署

1. 构建网站：`hugo --minify`
2. 进入 `public` 目录
3. 初始化 Git 仓库并推送到 GitHub

## 常见问题解答

### Q: 如何自定义主题？
A: 可以在 `layouts` 目录下创建与主题相同结构的文件，覆盖默认主题。

### Q: 如何添加自定义 CSS？
A: 在 `assets/css` 目录下创建自定义 CSS 文件，并在配置文件中引用。

希望本指南对你有所帮助！如果你有任何问题，欢迎在评论区留言。
