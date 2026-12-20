# 末心的笔记 · Hugo + Reimu

从旧 Hexo 站（`Moxin1044/Moxin1044.github.io`，Hexo 8.1.2 + Butterfly 5.5.1 构建成品）迁移来的 Hugo 站点。
主题：[Reimu](https://github.com/D-Sketon/hugo-theme-reimu)（博丽灵梦风格），带侧边栏、封面、深色模式、归档、分类/标签、评论区。

## 本地

需要 Hugo extended ≥ 0.158 与 Dart Sass（Reimu 编译 SCSS 用）：

```bash
export PATH=/home/moxin/Tools/dartsass:/home/moxin/Tools/hugo:$PATH
hugo server --bind 0.0.0.0 --port 1313 --baseURL http://192.168.10.20:1313/
hugo --gc --minify --cleanDestinationDir
```

## 目录

- `hugo.toml` 站点基础配置（语言、markup、分页、输出格式）
- `config/_default/params.yml` 主题配置（菜单、头像、banner、社交、评论、组件）
- `content/posts/` 迁移来的 117 篇文章，URL 保持 `/posts/<slug>/`
- `content/archives/_index.md` 归档页；`content/about.md` 关于页
- `content/posts/_index.md` 用于禁止生成 `/posts/` 列表页（draft: true）
- `static/attachments/` 735 张图，`static/img`、`static/images`、`static/assets` 旧站资源
- `static/avatar/avatar.webp` 头像；`data/` 为 Reimu 的 covers/friends/vendor 数据
- `themes/hugo-theme-reimu/` 主题（以普通文件提交进仓库，非 submodule）
- `.github/workflows/pages.yml` 安装 Hugo + Dart Sass → 构建 → deploy-pages

## 写文章

```bash
hugo new content posts/my-post.md
```

front matter 常用：`title`、`date`、`tags`、`categories`、`url`、`cover`（列表卡片封面）、`banner`（文章页头图，缺省回退 cover）、`comments`。

## 评论

评论区基于 **utterances**（GitHub Issues）：`config/_default/params.yml` 中 `comment.default = "utterances"`，`utterances.repo = "Moxin1044/Moxin1044.github.io"`、`issue_term = "pathname"`。

- 每篇文章首次有人评论时，utterances 自动在该仓库建一个标题为文章 pathname 的 Issue，评论即 Issue 回复。
- 需要仓库已安装 GitHub App **utterances**（https://github.com/apps/utterances）并授权该仓库。
- 关于页通过 front matter `comments: false` 关闭评论区。

## 迁移

旧站只有构建成品，迁移脚本 `/home/moxin/Work/backups/hexo_to_hugo.py`（HTML → Markdown，还原标题、日期、标签、分类、封面、正文，图片改写为 `/attachments/...`）。
旧仓库镜像备份 `/home/moxin/Work/backups/Moxin1044.github.io.git`（含 main、master 全部历史）。
切换 Reimu 前的 Stack 配置与内容备份在 `/home/moxin/Work/backups/blog-stack-backup/`。

## 发布

已部署到 `https://moxin1044.github.io/`（仓库 `Moxin1044/Moxin1044.github.io`，main 分支存站点源码，GitHub Actions 构建并发布）。

- 推送 `main` 自动触发 `.github/workflows/pages.yml`（Hugo 0.172.3 + Dart Sass 1.109.0 → build → deploy-pages）。
- 仓库 Settings → Pages → Source 为 **GitHub Actions**（`build_type=workflow`）。
- 回滚：旧站用 `/home/moxin/Work/backups/Moxin1044.github.io.git` 强推回 main 并把 Pages Source 改回 branch；仅回退主题则用 git 历史还原 Stack 版配置。
