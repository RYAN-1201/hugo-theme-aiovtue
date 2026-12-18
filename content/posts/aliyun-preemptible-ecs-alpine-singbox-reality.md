---
title: "阿里云海外抢占式梯子避坑记录"
description: "今天把新加坡和香港两台抢占式 ECS 跑通了。Alpine 3.25 加 sing-box VLESS Reality，中间踩了三个坑，顺便把价格和测速记下来。"
date: 2026-12-18T09:00:00+08:00
lastmod: 2026-12-18T11:18:33+08:00
cover: "/images/covers/aliyun-preemptible-ecs-alpine-singbox-reality.png"
categories:
  - 随笔
tags:
  - 建站
  - 日常
draft: false
---

今天把阿里云新加坡和香港各一台抢占式机器跑通了。系统是自己做的 Alpine 3.25，上面跑 sing-box，协议用 VLESS Reality Vision。过程不算长，但有三个坑是实打实踩到的，不记下来下次还得再踩一遍。

下面的 IP、实例号、密钥、桶名全是占位符。真要照着做，换成你自己的，别把我这页里的尖括号原样贴上去。

### 给 Agent 的操作提示词

把这段提示词交给 agent，它就能按本文步骤配置。

```text
你是执行助手。请阅读这篇文章《阿里云海外抢占式梯子避坑记录》，并按文章步骤，在用户自己的阿里云中国站账号上完成配置。文章链接：https://blog.fengl.xyz/posts/aliyun-preemptible-ecs-alpine-singbox-reality/

目标
- 先问用户要开哪个地区，选项有六个：中国香港 cn-hongkong、新加坡 ap-southeast-1、日本东京 ap-northeast-1、韩国首尔 ap-northeast-2、德国法兰克福 eu-central-1、美国硅谷 us-west-1，也可以开其中多个。用户已经说了要开哪个地区，就按用户说的来。
- 系统使用自定义 Alpine 3.25。
- 节点使用 sing-box 的 VLESS + Reality + Vision，监听 TCP 443。不要安装 Hysteria2。
- 交付每台机器一条 vless:// 链接。用户要二维码时再生成。不要擅自把节点加入已有订阅。

开始前先确认
- 这是用户自己的阿里云实名账号。在机器上部署代理有风控、限速、封实例，甚至影响实名账号的风险。先说明这个风险，得到用户明确同意后再安装节点。
- 抢占式 ecs.e-c4m1.large 要求账户可用余额至少 ¥100。这是门槛，不是套餐费。
- 任何下单、付款、更换系统盘、释放实例，都先把地域、规格、实时价格和影响说清楚，等用户明确同意后再点。不要开通付费附加项，不要打开自动续费。
- 不要把 SSH 私钥、UUID、Reality 私钥、vless:// 链接、节点二维码、手机号或账号信息写进公开文章、群聊或日志摘要。文章里的尖括号都是占位符，必须换成现场生成或用户提供的值。

按这个顺序做
1. 开通 CDT 按流量计费。非大陆地域每月有免费出站流量，提醒用户可以自设流量告警。
2. 准备 Alpine 3.25 自定义镜像：QCOW2，BIOS。上传到同地域私有 OSS，再导入为自定义镜像。不要把桶名写进公开内容。
3. 购买抢占式 ecs.e-c4m1.large：2 核、512 MiB、系统盘按教程控制在 1 GiB ESSD、分配公网 IPv4、BGP、CDT 流量计费、峰值 100 Mbps。安全组只放行 TCP 22、TCP 443 和 ICMP，不要开放 3389。下单前核对实时价格并等待用户确认。
4. 这套 Alpine 镜像不会把密钥注入 root。用 cloud-init user-data 把用户的 SSH 公钥同时写入 /root/.ssh/authorized_keys 和 /home/alpine/.ssh/authorized_keys。
5. 更换系统盘前使用普通停机，不要用节省停机，否则公网 IP 会被收回。换成 alpine-3.25 自定义镜像。更换操作系统界面里系统盘容量默认可能显示 20 GiB，必须改回 1 GiB 再确认。
6. SSH 不要用 root。Alpine 3.25 的 root 默认锁定，root 登录会失败。使用：ssh -i <私钥路径> alpine@<PUBLIC_IP>。需要 root 权限时用 doas。不要为了省事解锁 root，除非用户明确同意。
7. 安装依赖时，二维码工具不要装名为 qrencode 的包。Alpine 3.25 应安装 libqrencode-tools，装好后才有 /usr/bin/qrencode。
8. 不要直接用 Alpine 仓库里的 sing-box 1.13.21 做 Reality 服务端。它可能出现配置检查通过、443 在监听，但握手失败，日志为 REALITY: processed invalid connection。改用官方 sing-box 1.14.9 linux-amd64-musl 静态包替换 /usr/bin/sing-box，替换前备份旧文件，然后重启服务。配置不用因此改掉。
9. 服务端配置放在 /etc/daodao-node/config.json。协议为 VLESS，flow 为 xtls-rprx-vision，SNI 和 Reality 握手目标为 www.microsoft.com，客户端 fingerprint 为 chrome。UUID、Reality 密钥对和 short id 在服务器上现场生成。
10. Alpine 使用 OpenRC。服务脚本为 /etc/init.d/daodao-node，执行 sing-box run -c /etc/daodao-node/config.json。加入开机启动并启动。
11. 客户端链接模板：
    vless://<UUID>@<PUBLIC_IP>:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.microsoft.com&fp=chrome&pbk=<PUBLIC_KEY>&sid=<SHORT_ID>&type=tcp#<节点名>
    pbk 填 Reality 公钥，不是私钥。
12. 先在服务器本机用客户端配置连接 127.0.0.1:443，确认出口是这台机器自己的公网 IP。本机不通时先查 sing-box 版本、配置和服务日志，不要先怪安全组。本机通、外部不通时，再查 TCP 443 是否放行。
13. 不要主动更换公网 IP。用户明确要求时再做，并提醒节省停机会改变公网 IP。

完成后向用户报告
- 地域、实例是否在运行、系统版本、正在运行的 sing-box 版本、443 是否监听。
- 每台机器的 vless:// 链接。只发给用户本人。
- 实际看到的价格，以及有没有额外扣费。
- 遇到的失败和已经采取的处理。不要把未验证的步骤说成已经完成。
```

### 规格和钱

两台都是阿里云中国站的抢占式 `ecs.e-c4m1.large`：2 核，512 MiB 内存，1 GiB ESSD 系统盘，BGP 多线，CDT 按流量计费，带宽峰值 100 Mbps。

我这边看到的时价，新加坡大约 ¥0.0039，香港大约 ¥0.0055。两台加起来，一个月也就 ¥7 上下。便宜是真便宜，但抢占式不是白嫖，账户可用余额得先有 ¥100。这不是套餐费，是按量扣的门槛。不用了把机器放掉，剩下的余额可以退。

CDT 在非大陆地域是共用的，每月有 200 GB 免费出站流量。超了就按量走，建议自己设个流量告警，别月底才发现。

这是 CDT 云数据传输的控制台截图。账号名已经遮掉了。

![CDT 云数据传输概览](/images/aliyun-ecs-reality/shots/01-cdt-overview.png)

这套能开哪些地区？叨叨教程里列了六个可选的：

- 中国香港（cn-hongkong）：大约 ¥4/月，延迟最低
- 新加坡（ap-southeast-1）：大约 ¥3.2–3.8/月
- 日本东京（ap-northeast-1）：大约 ¥3.2–3.8/月
- 韩国首尔（ap-northeast-2）：大约 ¥3.2–3.8/月
- 德国法兰克福（eu-central-1）：大约 ¥2.6–3.2/月，六个里最便宜，延迟大约 150–220ms
- 美国硅谷（us-west-1）：大约 ¥3.2–3.8/月，延迟大约 150–220ms

这些价格是叨叨教程里按整月估的，实际多少钱，以下单页当时显示的为准。新加坡和香港这次已经开过了。六个地区都是机房 IP，不是家宽。

还有两点容易搞错：非大陆地区每月那 200 GB 免费出站流量是共用的，不是每个地区各送 200 GB。镜像、存储桶、密钥对、安全组和实例也必须在同一个地域，不能跨区混用。

### 整体怎么走

图先放这，后面按这个顺序说。

![从镜像到客户端的整体流程](/images/aliyun-ecs-reality/architecture-flow.svg)

镜像我用的是自定义 Alpine 3.25，格式 QCOW2，启动方式 BIOS。先丢到同地域的私有 OSS，再导入成自定义镜像。桶名别写进文章，这里就叫 `<OSS_BUCKET>`，地域用 `<REGION_ID>`。

香港这边导入后的自定义镜像就是 alpine-3.25。镜像 ID 和名称里能对上身份的部分已经遮掉。

![香港自定义镜像 alpine-3.25](/images/aliyun-ecs-reality/shots/02-custom-image-hk.png)

安全组只放行 TCP 22、TCP 443 和 ICMP。3389 别开，这台机器也没有远程桌面这回事。

香港购买页上，当前配置的市场价格是 ¥0.005528/时。安全组这边开的是远程登录和 443 相关规则。Workbench 远程连接的来源网段我遮掉了。

![香港抢占式购买配置，时价 ¥0.005528](/images/aliyun-ecs-reality/shots/03-purchase-hk.png)

买完之后两台都在跑。下面两张是控制台截图，实例 ID 和 IP 都遮了。新加坡那张上面还盖着安全防护权益的弹窗。

![新加坡实例](/images/aliyun-ecs-reality/shots/04-sg-instance.png)

![香港实例详情](/images/aliyun-ecs-reality/shots/05-hk-instance.png)

机器买下来之后，我是在阿里云 Cloud Shell（`shell.aliyun.com`）里写的 cloud-init `user-data`，把 SSH 公钥塞进去。写完记得**普通停机**。节省停机会把公网 IP 收走，后面全乱。停好了再换系统盘，换成 1 GiB 的这块 Alpine 3.25 自定义镜像。

这里有个界面坑：换盘时容量默认会跳回 20 GiB，得手动改回 1 GiB。换完之后根分区能用的空间大概 836 MiB，小是小，跑 sing-box 够了。

更换操作系统时选 alpine-3.25，系统盘默认就显示 20 GiB，别直接确认。这张也是控制台截图，实例 ID 和公网 IP 已经遮掉。

![更换操作系统，系统盘默认 20 GiB](/images/aliyun-ecs-reality/shots/06-replace-os.png)

协议我选的是 `sing-box`，`VLESS + Reality + Vision`，走 TCP 443。SNI 用 `www.microsoft.com`，fingerprint 用 `chrome`。不用自己的域名，也不用申请证书。Clash Verge（Mihomo）和小火箭都能直接吃。

Hysteria2 我特意没装。那个是 UDP，长期自己用，特征太明显，容易被封或者被限速。443 上装成正常网页的样子，省心一点。

公钥注入大概长这样，别填真钥匙：

```yaml
#cloud-config
runcmd:
- mkdir -p /root/.ssh /home/alpine/.ssh
- printf '%s\n' '<YOUR_SSH_PUBLIC_KEY>' > /root/.ssh/authorized_keys
- printf '%s\n' '<YOUR_SSH_PUBLIC_KEY>' > /home/alpine/.ssh/authorized_keys
- chmod 700 /root/.ssh /home/alpine/.ssh
- chmod 600 /root/.ssh/authorized_keys /home/alpine/.ssh/authorized_keys
- chown -R alpine:alpine /home/alpine/.ssh 2>/dev/null || true
- rc-service sshd restart || true
```

公钥两处都写了，但 root 被锁着，所以后面还是用 alpine 登录。

服务端 `config.json` 我留个骨架。UUID、私钥、short id 都换成你自己生成的：

```json
{
  "log": { "level": "info" },
  "inbounds": [
    {
      "type": "vless",
      "tag": "vless-in",
      "listen": "::",
      "listen_port": 443,
      "users": [
        { "uuid": "<UUID>", "flow": "xtls-rprx-vision" }
      ],
      "tls": {
        "enabled": true,
        "server_name": "www.microsoft.com",
        "reality": {
          "enabled": true,
          "handshake": {
            "server": "www.microsoft.com",
            "server_port": 443
          },
          "private_key": "<PRIVATE_KEY>",
          "short_id": ["<SHORT_ID>"]
        }
      }
    }
  ],
  "outbounds": [
    { "type": "direct", "tag": "direct" }
  ]
}
```

Alpine 没有 systemd，服务用 OpenRC。我放在 `/etc/init.d/daodao-node`：

```sh
#!/sbin/openrc-run
name="daodao-node"
command="/usr/bin/sing-box"
command_args="run -c /etc/daodao-node/config.json"
command_background=true
pidfile="/run/daodao-node.pid"
output_log="/var/log/daodao-node.log"
error_log="/var/log/daodao-node.log"
depend() { need net; after chronyd; }
```

加执行权限，丢进开机：

```sh
doas chmod +x /etc/init.d/daodao-node
doas rc-update add daodao-node
doas rc-service daodao-node start
```

客户端链接按这个模板拼，尖括号都要换掉：

```text
vless://<UUID>@<PUBLIC_IP>:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.microsoft.com&fp=chrome&pbk=<PUBLIC_KEY>&sid=<SHORT_ID>&type=tcp#ecs
```

自测别一上来就从家里连。先在机器上用一份客户端配置打 `127.0.0.1:443`。本机都不通，就不是安全组的事。本机通了、外面不通，再去看 443 放没放行。

### 今天踩的三个坑

三个都是换完盘之后当场碰到的。对照放在这张图里。

![三个坑：现象、原因和解法](/images/aliyun-ecs-reality/three-pitfalls.svg)

**坑 1：root 被锁死了。**

换完系统盘我习惯性 `ssh root@<PUBLIC_IP>`，直接报：

```text
User root not allowed because account is locked
```

去看 `/etc/shadow`，root 那行是 `root:!*`。Alpine 3.25 默认就把 root 锁上了。

公钥其实已经写进 `alpine` 这个用户了，`/etc/doas.conf` 里也有 `permit nopass alpine`。所以别去解锁 root，直接：

```sh
ssh -i <私钥路径> alpine@<PUBLIC_IP>
```

要装包、改配置，前面加 `doas`。这样更干净，也没必要专门给 root 开门。

下面这张不是屏幕截图，是按这次实操的命令输出整理出来的终端图。root 登录被拒，换成 alpine 能进去，再用 `doas` 提权。

![根据实操输出整理：root 被锁定，改用 alpine](/images/aliyun-ecs-reality/shots/07-root-ssh-denied.png)

**坑 2：`qrencode` 这个包名没了。**

我想给小火箭出个二维码，按老教程 `apk add qrencode`，仓库里找不到。Alpine 3.25 包名换了，装这个：

```sh
doas apk add libqrencode-tools
```

装完就有 `/usr/bin/qrencode`。二维码和节点链接一样，等于密码，别截图发到群里。

这张也是按实操记录整理的终端图，不是控制台截图。Alpine 3.25 里二维码工具要装 `libqrencode-tools`。

![根据实操记录整理：二维码工具包名是 libqrencode-tools](/images/aliyun-ecs-reality/shots/09-qrencode-package.png)

**坑 3：仓库里的 sing-box 1.13.21 做 Reality 服务端握手是坏的。**

这个坑最烦。`sing-box check` 全过，443 也在听。UUID、密钥、short id、SNI、系统时间我对了好几遍，没发现填错。本机回环、外面的 sing-box、Xray、Mihomo，握手全失败。

服务端日志是：

```text
TLS handshake: REALITY: processed invalid connection
```

客户端要么 `reality verification failed`，要么直接拿到微软自己的真证书。看起来像是 Reality 没接住，流量掉到了真实的 `www.microsoft.com`。

我把同一份配置换到官方 `sing-box 1.14.x`，马上就通。所以不是密钥问题，是 Alpine 3.25 源里的 `1.13.21` 有 bug。

最后用的是 GitHub Releases 上的静态包：`sing-box 1.14.9`，`linux-amd64-musl`。先把旧的备份掉，再换掉 `/usr/bin/sing-box`：

```sh
cd /tmp
# 解压 sing-box-1.14.9-linux-amd64-musl.tar.gz 之后
doas cp /usr/bin/sing-box /usr/bin/sing-box.1.13.21.bak
doas cp sing-box-1.14.9-linux-amd64-musl/sing-box /usr/bin/sing-box
doas chmod +x /usr/bin/sing-box
sing-box version
doas rc-service daodao-node restart
```

重启完就通了，没有再改配置。

换完之后的状态也整理成了终端图，不是截图。系统是 Alpine 3.25.0，跑着的是 sing-box 1.14.9，服务已启动并监听 443。仓库里换下来的旧版备份是 1.13.21。

![根据实操输出整理：Alpine 3.25 与 sing-box 1.14.9](/images/aliyun-ecs-reality/shots/08-singbox-version.png)

### 新加坡和香港比了一下

两台规格一样，测的也是同一套东西。图上是今天的数。

![新加坡和香港的价格、IP 质量和速度](/images/aliyun-ecs-reality/sg-vs-hk-benchmark.svg)

IP 质量用的 `ip.net.coffee`。新加坡 78 分，算良好。香港 90 分，更干净一点。两台都是阿里云 AS45102 的广播机房 IP，不是原生 IP。滥用评分都不高，拿了 12 家 DNSBL 去对，0 收录。

服务可用性不一样。香港这边受地区政策影响，ChatGPT、Claude、TikTok 用不了，Gemini 可以。新加坡能用的面更广。你要是主要拿来开这些，别买香港。

速度是在机器上用 `fast.com` 直测的，不是从家里拉。新加坡下载大约 123.8 Mbps，上传大约 96.3 Mbps，本地延迟 2 毫秒左右。香港下载大约 112.2 Mbps，换本地节点能到 126.9 Mbps，上传大约 103.1 Mbps，本地延迟也是 2 毫秒左右。两台都能贴近 100 Mbps 的峰值，这个我挺满意。

### 最后说几句

阿里云中国站是我自己实名的。拿它做转发，算敏感用途，有风控、限速、封实例，甚至牵连实名账号的可能。我这是轻量自用，拿来学习试一下。别共享，别转卖，余额也别往里多充。

抢占式随时可能被收走。一进节省停机，公网 IP 就变了，客户端链接得改。要稳定、要长期在线，别选这个。

SSH 私钥、`vless://` 链接、二维码，都跟密码一样。这篇里我全部换成了占位符，你自己生成的那份别贴出来。
