# ACL4SSR Rules

一套通用分流规则仓库，采用标准 ACL4SSR `.ini` 远程配置与 `.list` 规则集格式，适用于 Subconverter 以及支持 ACL4SSR 规则方案的各类客户端。

## 目录结构

- `rules.ini`：主规则方案配置（包含 `ruleset` 与 `custom_proxy_group` 策略组定义，通过 `.*` 与地区正则自动接入订阅中的实际节点）
- `rules/`：按用途拆分的纯文本 `.list` 规则集

## 规则集清单

| 文件 | 说明 | 规则数 |
| --- | --- | ---: |
| `rules/webrtc.list` | WebRTC / STUN 常用端口（3478-3479、5349-5350、19302-19309） | 12 |
| `rules/direct.list` | 局域网、私有网络、Tailscale 内网与进程、本地域名、国内常见服务与 CDN | 529 |
| `rules/proxy.list` | 通用境外服务、支付/Web3、日台动漫、Telegram IP 段、开发者平台与 IP 检测站点 | 423 |
| `rules/google.list` | Google 服务、Google AI（Gemini / AI Studio）及学术站点 | 166 |
| `rules/openai.list` | OpenAI / ChatGPT / Sora | 10 |
| `rules/claude.list` | Anthropic / Claude | 12 |
| `rules/us-region.list` | 地区受限 AI 平台与 TikTok | 23 |
| `rules/microsoft.list` | Microsoft、Office、Azure、Xbox、Copilot 与 GitHub | 63 |
| `rules/streaming.list` | YouTube、Netflix、Disney+、Twitch、Spotify 等流媒体 | 193 |
| `rules/download.list` | 网盘、AI 模型仓库、Linux 镜像源与大文件下载 CDN | 214 |
| `rules/steam.list` | Steam 与 Epic Games | 52 |
| `rules/spacex.list` | X (Twitter)、xAI / Grok、SpaceX、Tesla 与 Cursor | 44 |

## 使用方法

在支持 ACL4SSR 远程规则的客户端或转换工具中，填入 [rules.ini 的 Raw 地址](https://raw.githubusercontent.com/monokaiyo/acl4ssr-rules/main/rules.ini)。
