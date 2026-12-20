# 末心的笔记 · Hugo + Stack

从旧 Hexo 站（`Moxin1044/Moxin1044.github.io`，Hexo 8.1.2 + Butterfly 5.5.1 构建成品）迁移来的 Hugo 站点。
主题：[Stack](https://github.com/CaiJimmy/hugo-theme-stack) v4.0.4，卡片式、带侧边栏/封面/深色模式/归档/搜索。

## 本地

需要 Hugo extended ≥ 0.157 与 Dart Sass（Stack 编译 SCSS 用）：

```bash
export PATH=/home/moxin/Tools/dartsass:/home/moxin/Tools/hugo:$PATH
hugo server --bind 0.0.0.0 --port 1313 --baseURL http://192.168.10.20:1313/
hugo --gc --minify --cleanDestinationDir
```

## 目录

- `hugo.toml` 站点配置（Stack 单文件配置：sidebar、widgets、菜单、社交链接）
- `content/posts/` 迁移来的 117 篇，URL 保持 `/posts/<slug>/`
- `content/page/archives|search|about/index.md` 三个页面（layout: archives / search / page，带 main 菜单）
- `static/attachments/` 735 张图，`static/img`、`static/images`、`static/assets` 旧站资源，`static/img/avatar.png` 侧边栏头像
- `themes/stack/` 主题（已提交进仓库）
- `.github/workflows/pages.yml` 安装 Hugo + Dart Sass → 构建 → deploy-pages

## 写文章

```bash
hugo new content posts/my-post.md
```

front matter 常用：`title`、`date`、`tags`、`categories`、`image`（封面）、`url`。

## 迁移

旧站只有构建成品，迁移脚本 `/home/moxin/Work/backups/hexo_to_hugo.py`（HTML → Markdown，还原标题、日期、标签、分类、封面、正文，图片改写为 `/attachments/...`）。
旧仓库镜像备份 `/home/moxin/Work/backups/Moxin1044.github.io.git`（含 main、master 全部历史）。

## 发布

已部署到 `https://moxin1044.github.io/`（仓库 `Moxin1044/Moxin1044.github.io`，main 分支存站点源码，GitHub Actions 构建并发布）。

- 推送 `main` 即自动触发 `.github/workflows/pages.yml`（Hugo 0.172.3 + Dart Sass 1.109.0 → build → deploy-pages）。
- 仓库 Settings → Pages → Source 为 **GitHub Actions**（`build_type=workflow`）。
- 旧站（Hexo 构建成品）完整备份在 `/home/moxin/Work/backups/Moxin1044.github.io.git`（mirror，含 main/master 历史）。
- 回滚旧站：用 mirror 里的 main 强制推回仓库，并把 Pages Source 改回 Deploy from a branch `/`。

## 评论

评论区基于 **utterances**（GitHub Issues）：`hugo.toml` 里 `params.comments.provider = "utterances"`，`repo = "Moxin1044/Moxin1044.github.io"`、`issueTerm = "pathname"`、`label = "comment"`。

- 每篇文章首次有人评论时，utterances 自动在该仓库建一个标题为文章 pathname 的 Issue，评论即 Issue 回复；`comment` 标签便于筛选。
- 需要仓库已安装 GitHub App **utterances**（https://github.com/apps/utterances），并把该仓库授权给它，否则会提示未安装、无法登录评论。
- 关于页通过 front matter `comments: false` 关闭评论区。
