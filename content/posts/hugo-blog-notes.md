---
title: "Hugo 博客搭建手记：从零到 GitHub Pages"
date: 2026-12-08
slug: "hugo-blog-notes"
description: "选型理由、主题结构、Actions 部署，以及一个极简主题的设计决策。"
tags: ["hugo", "blog", "github-pages"]
---

这篇笔记记录这个博客本身的搭建过程——从选型到上线的完整决策链，方便以后复用，也给想用同样路径的人一个参照。

## 为什么是 Hugo

静态博客生成器的主流选项里，Hugo 的差异点很实际：单个二进制文件、零依赖，不需要像 Jekyll 那样维护 Ruby 环境；构建速度毫秒级，几百篇文章也是秒出；主题生态最成熟。对"长期写作"这个需求来说，工具的维护成本比功能数量更重要。

## 结构决策

主题直接写在仓库的 `layouts/` 里，不引入 `themes/` 目录：一个博客不需要主题层的抽象，样式和模板放在一眼能看到的地方，改任何一处都只需要一个文件。

部署用 GitHub Actions 官方路径：推送到 `main` 触发构建，`hugo --minify` 产出 `public/`，由 `deploy-pages` 发布。源代码和发布产物分离，仓库里永远只有 Markdown 和模板。

## 设计原则

视觉参考了 [earendil.com](https://earendil.com) 的极简风格：暖纸灰底色、衬线体、近单色、大量留白。落地时给自己定了三条约束：

- 点缀色只出现在链接 hover，全站一个色值
- 日期和标签用等宽小字，营造编辑感
- 不用卡片、阴影、圆角——细线分隔就够了

风格统一不是靠装饰，是靠克制的规则集。

## 写作流

```bash
hugo new posts/my-post.md   # 新建草稿
hugo server -D              # 本地预览（含草稿）
# 完成后 front matter 里 draft: false，push 即发布
```

后续计划：归档页按年份分组、标签聚合页、以及把 2026 年的 AI 项目复盘整理成系列文章。
