---
# 关于页：正文写在下方 Markdown 中；layout: about 使用主题关于模板
title: "关于我"
layout: "about"
cover: "/hero/hero-2.png"
date: 2026-12-17
tocStartLevel: 2
tocEndLevel: 3
---

### 我是谁

你好，我是风岚，英文里一般写成 FengLan。网上如果先搜到我，多半是 GitHub 账号 [RYAN-1201](https://github.com/RYAN-1201)。

这里不是简历，也不是人设页。我更想留一块自己的地方：技术上绕过的弯、觉得好用的小工具、偶尔追的番，还有那些丢进聊天记录就再也翻不出来的想法。信息刷得再快，隔两天也接不上。写下来，至少以后的我还能找到。名字就用风岚，博客叫风岚の博客。一个人的站点，叫法简单一点就好，不必再起一层。

### 折腾些什么

平时围着这些事转：

- **Web 和静态站点。** 这个博客用 Hugo 写，主题是 [hugo-theme-aiovtue](https://github.com/AIOVTUE/hugo-theme-aiovtue)，再按自己的习惯改过一圈。
- **Cloudflare。** 站点放在 Pages 上。国内打开有时偏慢，就用 Worker 做路由，再挂一条优选 CNAME，把延迟尽量压到能接受的范围。
- **域名和小工具。** 能写成脚本或小项目的，我不想每次都手工重来一遍。
- **日常设备。** 电脑是 Windows，手机是 iPhone。听歌用波点音乐，所以博客里没有再塞一个内嵌播放器，页面干净一点更好。
- **B 站。** 我常在 [这里](https://space.bilibili.com/3691003565312954) 看番。看过的记录会同步到博客的追番页，不必另开一份清单。

开源这边，我在维护 [Mi Health Pro](https://github.com/RYAN-1201/mi-health-pro)。进度、踩坑和后面想做的事，会写在博客里，不再只丢在仓库的提交说明中。

### 关于这个博客

[风岚の博客](https://blog.fengl.xyz/) 在 2026 年 12 月 17 日上线。

主题原本是一套偏粉的颜色。头像换上之后，整站改成了更接近那件蓝外套的蓝：亮色大约 `#4A89F3`，暗色大约 `#6CA6FF`。首页背景里的视频、用不上的外链，还有音乐播放器，都关掉了。想先把阅读留干净。

评论接的是 ZeroCat 上的 Waline。追番页连的是我的 B 站账号。站点托管在 Cloudflare Pages，补了 HSTS、`X-Frame-Options`、`X-Content-Type-Options` 和 `Referrer-Policy`，也配了 Web Manifest 和图标。安全头和基础 SEO 补齐之后，宝塔 SEO 评分到了 100 分。国内访问则靠 Worker 路由和优选 CNAME，多地打开时延迟大体稳定在 100 毫秒上下。

以后会写三类东西：折腾和踩坑、开源项目的进展、偶尔的追番和生活碎片。更新不会很密，但希望每篇都是我自己还想再看一遍的。写完如果连我都不想点开，那篇就不该发出去。

### 找到我

- GitHub：[RYAN-1201](https://github.com/RYAN-1201)
- 项目：[Mi Health Pro](https://github.com/RYAN-1201/mi-health-pro)
- Bilibili：[风岚](https://space.bilibili.com/3691003565312954)
- 博客：[blog.fengl.xyz](https://blog.fengl.xyz/)

路过的话，欢迎到[留言页](/comment/)打个招呼。不用写很长，说一声你从哪来的就好。
