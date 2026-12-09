---
title: "我的第一篇文章"
date: 2026-12-09T23:00:00+08:00
draft: false
tags:
  - 入门
  - 笔记
categories:
  - 日常
description: "这是我的第一篇笔记，记录使用 Hugo + GitHub Pages 搭建博客的过程"
---

## 开始

这是我的 Hugo 笔记站点，基于 **Hugo** + **GitHub Pages** 搭建，使用 PaperMod 主题。

## 记录

在这里记录学习心得、技术笔记和日常思考。

## 使用方式

1. 在 `content/posts/` 目录下创建 `.md` 文件
2. 用 Markdown 格式写笔记
3. `git push` 推送到 GitHub，自动部署上线

```bash
# 创建新文章
hugo new content posts/my-article.md

# 本地预览
hugo server -D

# 提交推送
git add .
git commit -m "new post"
git push
```

祝你写作愉快！
