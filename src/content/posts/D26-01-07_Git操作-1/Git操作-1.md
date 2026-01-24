---
title: Git操作-1
published: 2026-01-08
image: https://wangyk.oss-cn-chengdu.aliyuncs.com/blog/git.svg
tags: [Git]
category: 代码
discription: Git入门操作
draft: false
---

# Git基础配置

1. 设置用户信息

```shell
# 设置用户名（提交时显示的作者名）
git config --global user.name "Your Name"

# 设置邮箱（提交时关联的邮箱）
git config --global user.email "your.email@example.com"
```

2. 设置默认编辑器

```shell
# 例如使用 VS Code 作为默认编辑器
git config --global core.editor "code --wait"

# 或使用 Vim
git config --global core.editor "vim"
```

3. 设置默认分支名称

```shell
# 将新仓库的默认分支设为 main（而非 master），现在用main作为主分支比较多
git config --global init.defaultBranch main
```

4. 配置别名

```shell
# 简化常用命令
# 例如这个就是将git checkout进行alias为git co
git config --global alias.co checkout
git configure --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
```

5. 设置换行符处理

```shell
# Windows 推荐
git config --global core.autocrlf true

# macOS/Linux 推荐
git config --global core.autocrlf input
```

6. 启用颜色输出

```shell
git config --global color.ui auto
```

7. 查看所有全局配置

```shell
git config --global --list
```

8. 删除某项配置

```shell
# 删除某个 key
git config --global --unset user.name

# 如果是多值配置（如 alias），需加 --unset-all
git config --global --unset-all alias.st
```

9. 打开配置文件直接编辑

```shell
git config --global --edit
```

**补充说明**：

- `--global`是用户级配置；若省略，则只对当前仓库生效（写入 `.git/config`）
- 还有 `--system`（系统级，影响所有用户）和 `--local`（仓库级，默认）等作用域
- 配置优先级：`local > global > system`

