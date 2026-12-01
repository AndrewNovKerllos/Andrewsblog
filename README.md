# Kerllos Blog (`andrewnov.kerllos.top`)

基于 [Astro](https://astro.build) 搭建的个人博客，托管于 GitHub Pages。

## 本地开发

```bash
npm install
npm run dev
```

访问 `http://localhost:4321` 即可预览。

## 撰写新文章

在 `src/content/blog/` 目录下新增 `.md` 或 `.mdx` 文件即可，Frontmatter 格式如下：

```yaml
---
title: '文章标题'
description: '文章简介'
pubDate: '2026-12-02'
tags: ['标签1', '标签2']
---
```

## 部署到 GitHub Pages（自有域名 `kerllos.top`）

1. 在 GitHub 上新建一个仓库（如 `kerllos-blog`），并将本地代码推送到 `main` 分支：
   ```bash
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
2. 打开仓库的 **Settings → Pages**：
   - **Build and deployment → Source** 选择 **GitHub Actions**。
   - **Custom domain** 填写 `kerllos.top` 并保存（项目内 `public/CNAME` 已包含 `kerllos.top`）。
3. 在域名服务商（DNS）添加解析记录：
   - 类型 `A`，主机记录 `@`，记录值分别添加以下 4 个 GitHub Pages IP：
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - （可选）类型 `CNAME`，主机记录 `www`，记录值 `<你的用户名>.github.io`
4. 等待 DNS 生效后，在 GitHub Pages 设置中勾选 **Enforce HTTPS**。
