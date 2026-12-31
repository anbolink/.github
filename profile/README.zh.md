[English](https://github.com/anbolink) | **简体中文**

# 安泊 VPN（AnboVPN）

**独享原生 · 住宅 · 家宽 IP · HTTP/SOCKS5 代理 IP · Linux 透明网关 · 通用流量套餐（共享 IP）**

[安泊 VPN](https://www.anbolink.com/zh) 四大接入方式的技术文档、开源诊断工具与配置工作流。

## 四大核心接入方式

| 接入方式 | 核心特点 | 官网页面 | 技术文档 |
|---|---|---|---|
| **通用流量套餐（共享 IP）** | 一个账户不限设备（Windows / macOS / Android / Linux、Chrome 扩展及 Clash / sing-box / Shadowrocket 订阅），注册送一次性 10 GB 体验流量（有效期 1 个月） | [流量套餐](https://www.anbolink.com/zh/pricing) | [使用指南](https://anbolink.github.io/zh/products/shared-data-plans) |
| **独享原生 · 住宅 · 家宽 IP** | 单人独占固定 IP、住宅 IP 与 ISP 家宽 IP，独立流量额度，支持 AI 专线优化场景 | [独享 IP](https://www.anbolink.com/zh/residential-ip) | [使用指南](https://anbolink.github.io/zh/products/dedicated-residential-ip) |
| **HTTP / SOCKS5 代理 IP** | 直出 `host:port:user:pass` 凭据与来源 IP 白名单，免装本机 VPN 客户端，适配指纹浏览器与脚本接入 | [代理 IP](https://www.anbolink.com/zh/proxy-ip) | [使用指南](https://anbolink.github.io/zh/products/http-socks5-proxy) |
| **Linux 透明网关** | 支持 Debian / Ubuntu（`amd64` / `arm64`）一行 root 命令部署，让整个局域网或工作站集群统一出站 | [透明网关](https://www.anbolink.com/zh/gateway) | [使用指南](https://anbolink.github.io/zh/products/linux-network-gateway) |

## 开源项目

| 项目 | 说明 | 链接 |
|---|---|---|
| [`proxy-check-cli`](https://github.com/anbolink/proxy-check-cli) | 零依赖 Node.js 命令行工具，用于验证 HTTP CONNECT 与 SOCKS5 代理、测量握手延迟并核查出口 IP 与 ASN 信息 | [仓库](https://github.com/anbolink/proxy-check-cli) · [中文说明](https://github.com/anbolink/proxy-check-cli/blob/main/README.zh.md) · [文档](https://anbolink.github.io/zh/cli/getting-started) |
| [`ipcheck`](https://github.com/anbolink/ipcheck) | 高并发、零依赖 Go 开源库与单文件 CLI，支持代理池批量筛查、出口 IP / ASN 检测、四段握手延迟、rDNS 反查与 AI 平台可达性探测 | [仓库](https://github.com/anbolink/ipcheck) · [中文说明](https://github.com/anbolink/ipcheck/blob/main/README.zh-CN.md) · [pkg.go.dev](https://pkg.go.dev/github.com/anbolink/ipcheck) · [Releases](https://github.com/anbolink/ipcheck/releases) |
| [`anbolink.github.io`](https://github.com/anbolink/anbolink.github.io) | 中英双语技术文档，覆盖接入架构选型、协议排错、ASN 核验与透明网关检查清单 | [简体中文](https://anbolink.github.io/zh/) · [English Docs](https://anbolink.github.io/) |

## 免费浏览器在线网络工具

可在 [anbolink.com/zh/tools](https://www.anbolink.com/zh/tools) 直接进行浏览器端快速检测：

| 工具 | 检测内容 | 链接 |
|---|---|---|
| **SOCKS5 代理检测** | 在线测试 SOCKS5 代理连通性与出口地址 | [anbolink.com/zh/tools/socks5-proxy-test](https://www.anbolink.com/zh/tools/socks5-proxy-test) |
| **HTTP 代理检测** | 检查 HTTP 代理可达性与返回状态 | [anbolink.com/zh/tools/http-proxy-test](https://www.anbolink.com/zh/tools/http-proxy-test) |
| **DNS 泄漏检测** | 核查 DNS 解析请求是否泄漏到隧道之外 | [anbolink.com/zh/tools/dns-leak](https://www.anbolink.com/zh/tools/dns-leak) |
| **WebRTC 泄漏检测** | 检测是否通过 WebRTC 暴露局域网或公网 IP | [anbolink.com/zh/tools/webrtc-leak](https://www.anbolink.com/zh/tools/webrtc-leak) |
| **ASN 查询** | 查看自治系统归属及 ISP / 数据中心分类 | [anbolink.com/zh/tools/asn-lookup](https://www.anbolink.com/zh/tools/asn-lookup) |
| **Who Am I** | 查看当前公网 IP、请求头及网络元数据 | [anbolink.com/zh/tools/who-am-i](https://www.anbolink.com/zh/tools/who-am-i) |
| **全部工具** | 完整 IP、端口、延迟与 AI 地区检测工具集 | [anbolink.com/zh/tools](https://www.anbolink.com/zh/tools) |

## 相关链接

- 官网（中文）：[https://www.anbolink.com/zh](https://www.anbolink.com/zh)（English：[https://www.anbolink.com](https://www.anbolink.com)）
- 技术文档：[https://anbolink.github.io/zh/](https://anbolink.github.io/zh/)（English：[https://anbolink.github.io/](https://anbolink.github.io/)）
- DEV Community：[https://dev.to/elena_zitha_anbo](https://dev.to/elena_zitha_anbo)
- X：[https://x.com/AnBoHQ](https://x.com/AnBoHQ)
