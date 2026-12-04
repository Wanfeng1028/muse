# gpt-subscribe-studio-1

来源：`https://github.com/crhywun/gpt-subscribe-studio-1`

性质：第三方开源项目源码归档（只存档，不改动）。

## 项目简介

ChatGPT Plus 直卡支付协议：服务端复放网页结账流程，把授权请求送到发卡行。流程是导入 session → 建 Plus 结账（oaics_ custom）→ 换美国免税州地址重算税费 → hCaptcha → CToken → 商户 confirm → Stripe Intent confirm → 核验订阅生效。hCaptcha 由独立的求解服务处理，订单与 session 金库是进程内存态，每单只提交一次。

- 只支持 Plus；Pro / Pro Lite / Pro Max / Go / Team 不在支持范围，相关实现仅在 docs/archive 里作参考
- 语言：Python 3.12（服务端）+ 前端（pnpm）
- 许可证：仓库根目录未见 LICENSE 文件，以上游为准
- Stars 451 / Forks 311（2026-12-04）

## 归档信息

- 归档日期：2026-12-04
- 上游 commit：`c2188d43b6d58a8811362367cc8d8c96dc804c58`（`docs: 项目名更正为「直卡支付协议」`）
- 包：`gpt-subscribe-studio-1-20261204-c2188d4.tar.gz`（源码 416 个文件，`.git` 已去除）
- SHA256：`176a5effcfea22c13f86a697ca3bcda42c4c1c7dc888d990aff742bedc0058b9`
- 解包：`tar -xzf gpt-subscribe-studio-1-20261204-c2188d4.tar.gz`

## 与 Lumipass 的关系

Lumipass 协议支付方案（`~/workspace/lumipass-protocol/plan.md`）的参考仓之一（代号 gss），oaics_ 链路的参考实现：HAR 对齐引擎、hCaptcha token 前置、CToken、checkpoint 恢复、指纹 profile 全链路。直接复用限于 Plus，主力 Pro 200 / Go 需按此链路自行改造。
