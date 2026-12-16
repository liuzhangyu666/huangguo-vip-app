# 黄果VIP去广告版 · iOS 构建

源码来自 [wlx219/huangguo-vip-app](https://github.com/wlx219/huangguo-vip-app)（公开仓库）。
本仓库只放构建流水线：push 后自动从上游拉取源码，在 macOS 云端构建未签名 IPA 并发布到 Release。

产物：`huangguo-vip-unsigned.ipa` —— 用 AltStore / Sideloadly 自签后安装到 iPhone。
免费证书每 7 天续签一次，AltStore 连同一 WiFi 自动续签。
