---
title: "博客 CF 优选避坑记录"
description: "博客放在 Cloudflare Pages 上，国内打开有点慢。12 月 17 日晚上折腾了一轮 CF 优选，中间踩了几个坑，最后留在 cf.vvhan.com。这篇把过程和测速记下来。"
date: 2026-12-18T12:54:00+08:00
lastmod: 2026-12-18T12:54:00+08:00
cover: "/images/covers/cloudflare-preferred-ip-blog.png"
categories:
  - 随笔
tags:
  - 建站
  - 日常
draft: false
---

博客是放在 Cloudflare Pages 上的。国外打开挺快，国内打开就有点慢。

12 月 17 日我把 AxisNow 和 CF 优选比了一下，最后定了 CF，让助手帮我做。那一晚上来回折腾了好几轮，中间踩了几个坑。这篇就按当时的顺序记一下，你要是也有个 Pages 站，可以照着弄自己的。

先说结果：现在用的是 Worker 路由，加一条灰云 CNAME，指到 `cf.vvhan.com`。线上这套我没动。

### 最后留下的是哪套

留下的是两样东西一起用：

- 一个 Worker，叫 `fengl-blog-proxy`，回源到 `https://fengl-blog.pages.dev`，路由是 `blog.fengl.xyz/*`
- 一条灰云 CNAME，`blog.fengl.xyz` 指向优选域名。灰云就是仅 DNS，不走 Cloudflare 代理

请求大概这么走：访客打开 blog.fengl.xyz，先解析到优选 CNAME 给的 IP，到了 Cloudflare 边缘，命中 Worker 路由 `blog.fengl.xyz/*`，Worker 再去 `fengl-blog.pages.dev` 取页面，然后返回给访客。

![示意图：访客经过优选 CNAME 和 Worker 路由到 Pages](/images/cf-youxuan/request-path.svg)

后面更新文章，还是照常部署到 Pages，不用管 Worker。

### 第一次配的时候

一开始是这样配的：

1. 建 Worker `fengl-blog-proxy`，回源到 `https://fengl-blog.pages.dev`。
2. 给它加路由 `blog.fengl.xyz/*`。
3. 把 Pages 上绑的自定义域名 `blog.fengl.xyz` 拿掉。不拿掉的话，它会把这个路由截走。
4. DNS 里把 `blog.fengl.xyz` 改成灰云 CNAME，指向 `cf.090227.xyz`。

配完一测，不行。问题出在第 4 步指的那个域名上。

### 坑一：汇总域名不是优选域名

`cf.090227.xyz` 本身是个优选域名的汇总页，打开是 [cf.090227.xyz/#/domains](https://cf.090227.xyz/#/domains)。直接 CNAME 到它，解析出来的是一堆普通的 CF IP，根本没优选上。

当时看到的是 61 个混在一起的 IP，60 个超时节点，电信平均 223ms。

下面是 12 月 17 日 21:22 的 ITDog ping 截图。一共 326 个节点，域名解析统计 61 个 IP。全部节点平均 192ms，电信 223ms，联通 244ms，移动 139ms。

![ITDog：blog.fengl.xyz 指向汇总域名 cf.090227.xyz 时的测速](/images/cf-youxuan/itdog-summary-domain.png)

那份列表里真正的优选目标，是通配的 `*.cf.090227.xyz`。后来 blog 指到了 `youxuan.cf.090227.xyz`，解析出来的优选 IP 就干净一些了。

### 中间试过 SaaS

中间我绑了卡，SaaS 也能用了。用了一会儿觉得不咋样，就说切到 SaaS 试试。

SaaS 那边是这么建的：回退源 `origin.fengl.xyz` 绑到 Pages，自定义主机名填 `blog.fengl.xyz`，加 TXT 验证，最后 SSL 变成 active。

然后又碰到一个坑。

### 坑二：没有 Worker 路由会报 Error 1000

在 Cloudflare 自己的 DNS 里，同一个区域的灰云 CNAME 如果指向 Cloudflare 的 IP，同时又没有 Worker 路由，就会报 Cloudflare Error 1000。

所以 Worker 路由不能拿掉，得留着。

![示意图：汇总域名和 Error 1000 两个坑](/images/cf-youxuan/two-pitfalls.svg)

后来我选了保持，就是继续用 Worker 路由加灰云 CNAME，不改成纯 SaaS。

### 坑三：SaaS 留下的多余解析

既然不用 SaaS 了，多出来的解析就删掉。删的是 `origin.fengl.xyz`、三条验证用的 TXT，还有多出来的 SaaS 回退源和自定义主机名。

删完 DNS 只剩一条：CNAME `blog.fengl.xyz` 指向 `youxuan.cf.090227.xyz`，仅 DNS。

换过去之后好了一些：电信平均从 223ms 降到 170ms，联通从 244ms 降到 203ms，超时节点从 60 个降到 34 个。

但还是不够稳。`youxuan.cf.090227.xyz` 会轮换几十个 CF 的 anycast IP，也没有按运营商分开。当时看到 59 个混在一起的 IP。

### 坑四：优选域名一次给太多 IP

我觉得还可以更快，就想试试那种每次只返回少量精选 IP 的优选 CNAME。

候选是从 WeTest、ipcece、huangbin 和 090227 这几个地方收的，用国内 DoH 和 HTTPS 核对过。最后把 CNAME 从 `youxuan.cf.090227.xyz` 换成了 `cf.vvhan.com`。还是灰云 CNAME 加 Worker 路由，别的没动。

国内 24 个节点测 `cf.vvhan.com`，结果是这样：

- 每次查询只返回 1 个精选 IP，而且按运营商分开
- 24 个节点一共见到 11 个不同的 IP
- 平均延迟大约 107ms，电信大约 96ms，移动大约 61ms，联通大约 186ms
- 之前的 youxuan 是 59 个 IP，大约 124ms

还有两个备选看过，但没用：

- `cloudflare.182682.xyz`：大约 107ms，ICMP 丢包更少，但每次查询返回 5 个 IP，一共 39 个
- `saas.sin.fan`：只有 6 个精选 IP，大约 131ms

### 自己的 Pages 站怎么配

照着下面弄你自己的站就行，别来改 blog.fengl.xyz 现在这条。

1. 站点继续放在 Cloudflare Pages。
2. 建一个 Worker，回源填你自己的 `xxx.pages.dev`。
3. 给 Worker 加路由，比如 `你的域名/*`。
4. 如果 Pages 上绑了同一个自定义域名，先把它拿掉，不然会把路由截走。
5. DNS 里加一条 CNAME，设成仅 DNS，指向一个真正的优选域名。先打开看看，确认它不是汇总页。
6. 用 ITDog 这种多地 ping 看一下：解析出来几个 IP，超时多不多，电信联通移动各自多快。
7. 要是一次返回很多 IP，又不按运营商分，就换一个每次只返回少量精选 IP 的。

### 最后

12 月 17 日 22:12 又用 ITDog 测了一次。322 个节点，地图基本是绿的，全部节点平均 163ms，电信 130ms，联通 286ms，移动 96ms。

![ITDog：blog.fengl.xyz 指向 cf.vvhan.com 之后的测速](/images/cf-youxuan/itdog-cf-vvhan.png)

测完我觉得就这样非常不错了。

所以现在还是这条：灰云 CNAME `blog.fengl.xyz` 指向 `cf.vvhan.com`，Worker 路由继续留着。
