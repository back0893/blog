---
title: 内网穿透-Cloudflare-tunnel
date: 2026-10-26
tags: [内网穿透, Cloudflare, tunnel]
draft: false
---

# 内网穿透-Cloudflare-tunnel
内网穿透使用Cloudflare-tunnel提供服务，记录下 配置过程还是比较简单，就是一些步骤和注意事项。


## 购买域名
必须购买一个域名或者使用免费的域名解析服务，因为必须使用Cloudflare提供的域名解析服务，才能实现后续的穿透，域名很便宜，价格在1元/年左右，不需要续费等操作。

## 配置dns解析
购买域名后需要将dns解析服务商设置为Cloudflare的dns解析服务，这一步最后在解析成功后，清理本地的dns缓存。

## 配置Cloudflare-tunnel
在 Zero Trust → Networks → Tunnels → 你的 Tunnel → Public Hostname​ 里逐条加内网提供服务的ip和端口
在一步骤 需要安装类似ngrok的工具，来实现内网穿透，可以跟随Cloudflare的文档和安装命令，安装完成后，在管理页面可以看到Tunnel的信息和状态。

## 访问
上面全部完成后，就可以通过域名访问内网服务了，在 Public Hostname中配置的二级域名，就可以访问到对应的服务


全程类似mdns过程，只是因为ip4的网络限制，在ip4使用mdns时不如ip6方便
虽然也提供tcp隧道，但是需要配合客户端一起使用，最好就是提供ws，http等协议实现tcp隧道。
