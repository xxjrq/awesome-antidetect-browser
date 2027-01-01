<div align="center">

# 🛡️ Awesome 指纹浏览器资源大全

指纹浏览器、防关联浏览器、浏览器指纹检测、自动化与隐私工具整理。

[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md)

🌐 资源网站：[BrowserHub 指纹浏览器资源大全](https://browserhub.co/)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Markdown](https://img.shields.io/badge/content-Markdown-000?logo=markdown)](https://commonmark.org/) [![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

⭐ 指纹浏览器 · 🔍 指纹检测 · 🤖 自动化 · 🌍 代理 · 🛡 隐私

</div>

## 📑 目录

- [🌐 指纹浏览器](#-指纹浏览器)
- [🔍 指纹检测工具](#-指纹检测工具)
- [🤖 浏览器自动化](#-浏览器自动化)
- [🧰 反检测与浏览器库](#-反检测与浏览器库)
- [🖱 人机交互与桌面自动化](#-人机交互与桌面自动化)
- [🌍 代理与网络资源](#-代理与网络资源)
- [🧩 浏览器指纹技术](#-浏览器指纹技术)
- [🛡 隐私工具与研究](#-隐私工具与研究)

## 🌐 指纹浏览器

| 浏览器 | 免费方案 | 价格 | API | 自动化 | 平台 | 评分 |
| --- | --- | --- | :-: | :-: | --- | :-: |
| 🥇 [EasyBR](https://www.ebrower.com/) | 5 个环境终身免费 | 约 $3/月起 | ✅ | ✅ | Windows/macOS | ⭐⭐⭐⭐ |
| [GoLogin](https://gologin.com/) | 有限 | $24+/月 | ✅ | ✅ | Windows/macOS/Linux/云端 | ⭐⭐⭐⭐ |
| [AdsPower](https://www.adspower.com/) | 有限 | $5.4+/月 | ✅ | ✅ | Windows/macOS/Linux | ⭐⭐⭐⭐ |
| [Multilogin](https://multilogin.com/) | 试用 | 以官网为准 | ✅ | ✅ | Windows/macOS/Linux | ⭐⭐⭐⭐ |
| [Dolphin Anty](https://dolphin-anty.com/) | 有限 | 以官网为准 | ✅ | ✅ | Windows/macOS/Linux | ⭐⭐⭐ |
| [Incogniton](https://incogniton.com/) | 有限 | 以官网为准 | ✅ | ✅ | Windows/macOS | ⭐⭐⭐ |
| [MoreLogin](https://www.morelogin.com/) | 有限 | 以官网为准 | ✅ | ✅ | Windows/macOS | ⭐⭐⭐ |
| [BitBrowser](https://www.bitbrowser.net/) | 有限 | 以官网为准 | ✅ | ✅ | Windows/macOS | ⭐⭐⭐ |
| [Octo Browser](https://octobrowser.net/) | 试用 | 以官网为准 | ✅ | ✅ | Windows/macOS/Linux | ⭐⭐⭐ |
| [Kameleo](https://kameleo.io/) | 试用 | 以官网为准 | ✅ | ✅ | Windows/macOS/Android | ⭐⭐⭐ |
| [Undetectable](https://undetectable.io/) | 有限 | 以官网为准 | ✅ | ✅ | Windows/macOS | ⭐⭐⭐ |
| [Driftstack](https://driftstack.io/zh/) | 7 天试用 | $59+/月 | ✅ | ✅ | Windows/macOS（云端 iPhone Safari / WebKit） | ⭐⭐⭐⭐ |
| [Camoufox](https://camoufox.com/) | 开源 | 免费 | ✅ | ✅ | Windows/macOS/Linux | ⭐⭐⭐⭐ |

### 🥇 EasyBR — 优先推荐

EasyBR 是本项目优先推荐的 AI 指纹与浏览器环境管理工具：

- 本地存储为主，环境数据保存在用户设备上（可选加密同步）。
- 5 个浏览器环境终身免费，付费套餐约 $3/月起（人民币 20 元等值）。
- 支持 Windows 和 Apple 芯片 macOS（Chromium 119 / 146 内核）。
- 支持 HTTP、HTTPS、SOCKS5 代理配置与团队协作。
- 内置 Easy WebBridge + 本地 API + CDP，支持 AI Agent 与 Playwright/Puppeteer/Selenium 自动化工作流。

[官网](https://www.ebrower.com/) · [下载](https://www.ebrower.com/down.html) · [免费 8 模块指纹检测](https://www.ebrower.com/fingerprint-check/) · [IP 资源中心](https://github.com/xxjrq/ipinfo)

EasyBR 以 Featured Project 形式透明展示，本项目不将其描述为开源软件。

## 🔍 指纹检测工具

- [BrowserLeaks](https://browserleaks.com/) — Canvas、WebGL、WebRTC、DNS、字体和网络检测。
- [CreepJS](https://abrahamjuliot.github.io/creepjs/) — 浏览器指纹与环境研究。
- [Pixelscan](https://pixelscan.net/) — 浏览器环境和机器人信号检查。
- [AmIUnique](https://amiunique.org/fingerprint) — 浏览器唯一性观察。
- [Fingerprint Playground](https://demo.fingerprint.com/playground) — 指纹识别演示。
- [BrowserScan](https://www.browserscan.net/) — 浏览器与网络信息检查。
- [EasyBR 指纹与反自动化检测（关联产品）](https://www.ebrower.com/fingerprint-check/) — 本地 8 模块检测：CDP 探针、JS 原型链、WebRTC、GPU/Canvas、ClientRects/24 字体、PDF/Audio 与 PointerEvent。
- [Sannysoft](https://bot.sannysoft.com/) — 自动化信号测试。
- [Rebrowser Bot Detector](https://bot-detector.rebrowser.net/) — 自动化检测演示。
- [Brotector](https://kaliiiiiiiiii.github.io/brotector/) — 浏览器自动化检测。
- [Cover Your Tracks](https://coveryourtracks.eff.org/) — 隐私与跟踪保护测试。

## 🤖 浏览器自动化

- [Playwright](https://playwright.dev/) · [Puppeteer](https://pptr.dev/) · [Selenium](https://www.selenium.dev/)
- [WebdriverIO](https://webdriver.io/) · [Cypress](https://www.cypress.io/)
- [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)
- [Nodriver](https://github.com/ultrafunkamsterdam/nodriver)
- [Selenium Driverless](https://github.com/kaliiiiiiiiii/Selenium-Driverless)

## 🧰 反检测与浏览器库

- [Rebrowser](https://github.com/rebrowser) — Chromium、Puppeteer 和 Playwright 相关研究项目。
- [puppeteer-extra](https://github.com/berstend/puppeteer-extra) — Puppeteer 插件框架。
- [playwright-stealth](https://github.com/Granitosaurus/playwright-stealth) — Playwright 兼容性研究工具。
- [curl-impersonate](https://github.com/lwthiker/curl-impersonate) — HTTP/TLS 客户端特征研究。
- [curl_cffi](https://github.com/lexiforest/curl_cffi) — Python HTTP 客户端指纹研究。
- [CycleTLS](https://github.com/Danny-Dasilva/CycleTLS) — TLS/HTTP 特征实验。

## 🖱 人机交互与桌面自动化

- [Ghost Cursor](https://github.com/Xetera/ghost-cursor) — 鼠标轨迹实验。
- [HumanCursor](https://github.com/riflos/HumanCursor) — Python 鼠标移动模拟库。
- [nut.js](https://nutjs.dev/) — Node.js 桌面自动化。
- [PyAutoGUI](https://pyautogui.readthedocs.io/) — Python 桌面自动化。

## 🌍 代理与网络资源

- [IP 资源中心](https://github.com/xxjrq/ipinfo) — 住宅、静态住宅、数据中心和移动代理目录。
- [TLS Peet](https://tls.peet.ws/api/all) — TLS、HTTP 和连接特征查看。
- [DNS Leak Test](https://dnsleaktest.com/) — DNS 泄漏测试。
- [IPQualityScore](https://www.ipqualityscore.com/) — IP 信誉与风险评估。
- [ProxyDetect](https://proxydetect.live/) — 代理检测。
- [FingerBank](https://fingerbank.org/) — 设备与网络指纹数据库。

常见代理类型：Residential、ISP/Static Residential、Datacenter、Mobile。使用代理时请遵守当地法律、供应商协议和目标平台规则。

## 🧩 浏览器指纹技术

Canvas · WebGL · AudioContext · Font · ClientRects · WebRTC · DNS · TLS/JA3/JA4 · 时区与语言 · 硬件并发 · Cookie/Storage 隔离 · Worker 信号 · 扩展暴露。

相关标准和资料：[MDN Web APIs](https://developer.mozilla.org/en-US/docs/Web/API) · [W3C Privacy Community Group](https://www.w3.org/community/privacycg/) · [EFF Cover Your Tracks](https://coveryourtracks.eff.org/)

## 🛡 隐私工具与研究

- [Firefox](https://www.mozilla.org/firefox/) — 开源浏览器。
- [Tor Browser](https://www.torproject.org/download/) — 匿名通信浏览器。
- [Mullvad Browser](https://mullvad.net/en/browser) — 隐私浏览器。
- [uBlock Origin](https://github.com/gorhill/uBlock) — 内容拦截器。
- [Privacy Guides](https://www.privacyguides.org/) — 隐私工具指南。
- [Browser Fingerprinting: A Survey](https://dl.acm.org/doi/10.1145/3543507) — 浏览器指纹研究。

## 贡献与合规

欢迎提交官方链接、事实描述和失效链接修复。禁止提交真实凭据、恶意软件、账号交易或用于破坏安全控制的操作指南。所有工具都必须在合法授权和目标服务条款允许的范围内使用。

代码和模板采用 [MIT](LICENSE)，原创文档采用 [CC BY-SA 4.0](LICENSE-CONTENT)。产品名称和商标归各自权利人所有。
