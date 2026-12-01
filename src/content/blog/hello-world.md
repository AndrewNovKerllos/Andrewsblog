---
title: 'Hello World — 基于 Astro 的博客上线了'
description: '使用 Astro 搭建个人博客，并部署到 GitHub Pages（andrewnov.kerllos.top）。'
pubDate: '2026-12-02'
tags: ['Astro', 'Blog']
---

欢迎来到我的个人博客 **[andrewnov.kerllos.top](https://andrewnov.kerllos.top)**！

这个博客使用 **Astro** 构建，托管在 **GitHub Pages** 上，通过 GitHub Actions 实现提交即自动部署。

## 如何撰写新文章？

只需要在 `src/content/blog/` 目录下新建一个 `.md` 或 `.mdx` 文件，例如 `my-new-post.md`：

```markdown
---
title: '文章标题'
description: '文章简介'
pubDate: '2026-12-02'
tags: ['随笔']
---

在这里开始撰写你的正文内容...
```

推送到 GitHub 仓库的 `main` 分支后，GitHub Actions 会自动重新构建并发布你的最新文章。
