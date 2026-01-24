---
title: Neovim配置
published: 2026-01-06
description: Neovim的安装及插件配置
image: https://wangyk.oss-cn-chengdu.aliyuncs.com/blog/neovim.svg
tags: [文本编辑, Neovim]
category: 编程
draft: false
---



# Neovim配置

## ⚡️安装准备

- Neovim>=0.11.2
- Git>=2.19.0
- Nerd Font字体，推荐使用[FiraCode Font](https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/FiraMono.zip)
- curl，用于[blink.cmp](https://github.com/Saghen/blink.cmp)(补全引擎)

## 🛠️初步安装

- 创建Neovim配置文件的备份

```shell
# required
mv ~/.config/nvim{,.bak}

# optional but recommended
mv ~/.local/share/nvim{,.bak}
mv ~/.local/state/nvim{,.bak}
mv ~/.cache/nvim{,.bak}
```



- 拉取lazyvim配置文件

```shell
git clone https://github.com/LazyVim/starter ~/.config/nvim
```



- 删除.git文件

```shell
rm -rf ~/.config/nvim/.git
```



- 启动Neovim