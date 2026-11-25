---
title: 这个博客是怎么搭起来的
published: 2026-11-25
description: Astro + Firefly，托管在 Cloudflare，改一行 Markdown 就能发布。
tags: ["建站", "Astro"]
category: "记录"
lang: "zh_CN"
---

## 用了什么

站点是 [Astro](https://astro.build) 加 [Firefly](https://github.com/CuteLeaf/Firefly) 主题搭的，静态生成，托管在 Cloudflare 上。写文章就是往 `src/content/posts` 里丢一个 Markdown 文件，推上去，剩下的交给构建。

选静态方案的理由很简单：没有数据库，没有后台要维护，页面是构建时生成好的 HTML，打开速度快，安全面上也没什么可攻的地方。

## 之后大概会写什么

技术上的折腾记录，踩过的坑，还有别处放不下的想法。更新不定期——写东西对我来说更像是留痕，而不是产出。

想订阅的话，首页侧边栏的 RSS 可以直接加到阅读器里。
