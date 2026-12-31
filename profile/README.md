**English** | [简体中文](https://github.com/anbolink/.github/blob/main/profile/README.zh.md)

# AnboVPN

**Dedicated Native & ISP Residential IPs · HTTP/SOCKS5 Proxies · Linux Network Gateways · Shared IP Data Plans**

Technical documentation, open-source diagnostics, and configuration workflows for [AnboVPN](https://www.anbolink.com) connectivity modes.

## Core Access Modes

| Access Mode | Summary | Website | Docs |
|---|---|---|---|
| **Shared IP Data Plans** | One account across unlimited devices (Windows, macOS, Android, Linux, Chrome extension, plus Clash / sing-box / Shadowrocket subscription URLs); new sign-ups include a one-time 10 GB trial data allowance (valid for 1 month) | [Pricing](https://www.anbolink.com/pricing) | [Guide](https://anbolink.github.io/products/shared-data-plans) |
| **Dedicated Native & ISP Residential IPs** | Single-tenant Dedicated IP, Residential IP, and ISP Residential IP exits with independent data quotas & AI-optimized routes | [Dedicated IP](https://www.anbolink.com/residential-ip) | [Guide](https://anbolink.github.io/products/dedicated-residential-ip) |
| **HTTP / SOCKS5 Proxy Access** | Direct `host:port:user:pass` credentials and source IP allowlists for fingerprint browsers & scripts without a local VPN app | [Proxy Access](https://www.anbolink.com/proxy-ip) | [Guide](https://anbolink.github.io/products/http-socks5-proxy) |
| **Linux Network Gateway** | One-command root setup on Debian / Ubuntu (`amd64` / `arm64`) to route an entire LAN or workstation cluster | [Network Gateway](https://www.anbolink.com/gateway) | [Guide](https://anbolink.github.io/products/linux-network-gateway) |

## Open-Source Projects

| Project | Description | Links |
|---|---|---|
| [`proxy-check-cli`](https://github.com/anbolink/proxy-check-cli) | Zero-dependency Node.js CLI to verify HTTP CONNECT and SOCKS5 proxies, measure handshake latency, and inspect exit IP & ASN metadata | [Repository](https://github.com/anbolink/proxy-check-cli) · [中文说明](https://github.com/anbolink/proxy-check-cli/blob/main/README.zh.md) · [Docs](https://anbolink.github.io/cli/getting-started) |
| [`ipcheck`](https://github.com/anbolink/ipcheck) | High-concurrency, zero-dependency Go library and CLI for proxy pool screening, exit IP / ASN inspection, phase timings, rDNS, and AI platform reachability | [Repository](https://github.com/anbolink/ipcheck) · [中文说明](https://github.com/anbolink/ipcheck/blob/main/README.zh-CN.md) · [pkg.go.dev](https://pkg.go.dev/github.com/anbolink/ipcheck) · [Releases](https://github.com/anbolink/ipcheck/releases) |
| [`anbolink.github.io`](https://github.com/anbolink/anbolink.github.io) | Bilingual (English / 简体中文) technical documentation covering access mode architecture, protocol debugging, ASN verification, and gateway checklists | [English Docs](https://anbolink.github.io/) · [简体中文](https://anbolink.github.io/zh/) |

## Free Browser-Based Network Tools

Run quick browser-side checks at [anbolink.com/tools](https://www.anbolink.com/tools):

| Tool | What It Checks | Link |
|---|---|---|
| **SOCKS5 Proxy Test** | Test SOCKS5 connectivity and exit address from the browser | [anbolink.com/tools/socks5-proxy-test](https://www.anbolink.com/tools/socks5-proxy-test) |
| **HTTP Proxy Test** | Verify HTTP proxy reachability and response behavior | [anbolink.com/tools/http-proxy-test](https://www.anbolink.com/tools/http-proxy-test) |
| **DNS Leak Test** | Check whether DNS queries leak outside your tunnel | [anbolink.com/tools/dns-leak](https://www.anbolink.com/tools/dns-leak) |
| **WebRTC Leak Test** | Detect local or public IP exposure via WebRTC | [anbolink.com/tools/webrtc-leak](https://www.anbolink.com/tools/webrtc-leak) |
| **ASN Lookup** | Inspect Autonomous System ownership and ISP / datacenter classification | [anbolink.com/tools/asn-lookup](https://www.anbolink.com/tools/asn-lookup) |
| **Who Am I** | Check current public IP, headers, and network metadata | [anbolink.com/tools/who-am-i](https://www.anbolink.com/tools/who-am-i) |
| **All Tools** | Full suite of IP, port, latency, and AI region checks | [anbolink.com/tools](https://www.anbolink.com/tools) |

## Links

- Website: [https://www.anbolink.com](https://www.anbolink.com) (简体中文: [https://www.anbolink.com/zh](https://www.anbolink.com/zh))
- Documentation: [https://anbolink.github.io/](https://anbolink.github.io/) (简体中文: [https://anbolink.github.io/zh/](https://anbolink.github.io/zh/))
- DEV Community: [https://dev.to/elena_zitha_anbo](https://dev.to/elena_zitha_anbo)
- X: [https://x.com/AnBoHQ](https://x.com/AnBoHQ)
