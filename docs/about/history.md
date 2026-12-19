# 历史

## 2025

- 01 月 27 日，blog 本地仓库（`/storage/3237-3931/Android/data/com.termux/files/git/blog/`）建立。
- 01 月 28 日，blog 远程仓库（<https://github.com/PumpkinJui/blog>）建立。
- 02 月 02 日，blog 仓库第一条 commit（<https://github.com/PumpkinJui/blog/commit/b52ae22ef28093d1540710a5a1f9b2189f875430>）产生。  
  同日，Cloudflare Pages 站点 `pumpkinjui.pages.dev` 成立。
- 03 月 20 日，blog 有了实际内容。
- 03 月 22 日，blog 的第一篇博文《[如何配置 GitBook-cli 环境](../blog/posts/240810_how_to_gitbook.md)》被提交。
- 04 月 05 日，blog 被命名为「PumpkinJui’s 自留地」。
- 06 月 18 日，注册顶级域名 `pumpkinjui.com`，注册商为 DNSPod，期限为一年。
- 06 月 21 日，Cloudflare Pages 站点被 CNAME 到 `cfp` 记录。
- 07 月 16 日，blog 新名「楠瓜室」被提出。
- 08 月 05 日，域名 ICP 备案以新名提交审核。
- 08 月 08 日，域名 ICP 备案管局审核通过，备案号为「蒙 ICP 备 2025029368 号 - 1」。  
  同日，域名接入 EdgeOne 全球服务区。  
  同日，`gd` 记录通过 EdgeOne Pages 服务成为 <https://github.com/PumpkinJui/groupdocs> 更换服务商的试验站。
  同日，「楠瓜室」替代「自留地」成为 blog 名称。
- 08 月 11 日，域名公安备案提交审核。  
  同日，`www` 记录通过 EdgeOne 服务对 Cloudflare Pages 站点进行加速访问。  
  同日，`cfp` 记录被删除，CNAME 记录转移到 `blog` 记录上。
  同日，`@` 记录被 301 重定向到 `www` 记录。
- 08 月 18 日，域名公安备案审核通过，备案号为「蒙公网安备 15010502002400 号」。  
  同日，域名公安备案变更主体申请提交审核（邮箱填错了）。
- 08 月 23 日，`obdocs` 记录通过 EdgeOne 服务对 <https://github.com/PumpkinJui/obdocs> 的 Cloudflare Pages 站点进行加速访问。
- 08 月 27 日，域名公安备案变更主体申请审核通过。
- 09 月 25 日，域名萌 ICP 备案提交审核。
- 09 月 27 日，域名萌 ICP 备案审核通过。

## 2026

- 01 月 05 日，`@` 记录先是从 EdgeOne 移除，改用显性 URL 记录进行重定向；然后发现更改后 `@` 记录只能通过 HTTP 访问，于是又恢复使用 EdgeOne 进行重定向。  
  同日，域名开启 HSTS，`max-age` 设定为 365 天，`includeSubDomains` 设定为开启，`preload` 设定为关闭。
- 02 月 17 日，`gd` 试验站下线，相应记录被删除。
- 05 月 18 日，注册顶级域名 `908878.xyz`，注册商为 Cloudflare，期限为九年。
- 06 月 01 日，`pumpkinjui.com` 续费一年。
- 06 月 08 日，开启 EdgeOne 全站缓存，节点缓存 TTL 为 30 天。
- 09 月 27 日，`pumpkinjui.com` NS 迁移到 Cloudflare，并消除了此前 `@` 的重定向问题。  
  同日，两个域名开启 DNSSEC，并修改了其他若干配置项，如 TLS 版本和 HTTPS 策略。  
  同日，向 Disroot 捐赠并提交 MX 申请，在 `pumpkinjui.com` 添加相应记录。
- 10 月 13 日晚，Disroot 通过上述申请。
- 10 月 14 日凌晨，添加 DKIM 记录，并修改 DMARC 记录为 quarantine。  
  同日晚，修改联络方式及其呈现方法。
- 10 月 19 日，设置了 LXGW Bright 系列字体，使用正文 <https://github.com/lxgw/LxgwBright> 和等宽 <https://github.com/lxgw/LxgwBright-Code>，支持正体和斜体，字重 400，由 [ZSFT](https://fonts.zeoseven.com/) 分发。  
  在字重上，这是一个不完美的实现。Code Regular 中文对应 Bright Medium，且受限于字体、ZSFT 和 SSG，无法引入粗体字重。  
  同日，添加了 LaTeX 支持。
- 10 月 20 日，为应对注册局涨价，`pumpkinjui.com` 提前续费一年。  
  同日，开启 `clientTransferProhibited`。
- 12 月 06 日至 07 日，将博客由 Material for MkDocs 迁移至 Zensical，并带来大量其他更新。作为存档，旧版框架在 [v1](https://github.com/PumpkinJui/blog/tree/v1) 分支可用，最后一个 commit（<https://github.com/PumpkinJui/blog/commit/f7a9c8aba4454145f6a5adfc519947b36fcbed80>）在 [Cloudflare Pages](https://v1.pumpkinjui.pages.dev/) 可用。更多细节见[相关博客](../blog/posts/261207_zensical.md)。
