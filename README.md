# proxy-rules

Proxy rules by client — **Loon + Clash + Surge + Quantumult X + Egern**, maintained by Muse.

> 做法：同一个 505 个服务，每种客户端一个目录，内容都是从同一批上游规则转换来的，不用再到处找格式。
> 每个文件头都写了来源上游，域名都是从上游实测过的规则里摘的，不是凭空编的。
> 解锁 / 破解类插件只挂链接、不镜像、不背书，涉及 MITM 证书和订阅绕过，用之前自己审。
> 收录时间：2026-11-17。

## 目录

| 目录 | 客户端 | 格式 | 文件数 | 订阅示例 |
| --- | --- | --- | ---: | --- |
| [Loon/](Loon/) | Loon | `.list`，不带策略组 | 505 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Loon/telegram.list`（订阅时 `policy=` 填自己的策略组） |
| [Clash/](Clash/) | Clash / Stash / Mihomo | `.yaml`，`payload:` 规则集 | 505 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Clash/telegram.yaml`（作 rule-provider / RULE-SET 引用） |
| [Surge/](Surge/) | Surge | `.list` 规则集，IP 行无 `,no-resolve` | 505 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Surge/telegram.list` |
| [QuantumultX/](QuantumultX/) | Quantumult X | `.list`，`HOST-SUFFIX` / `HOST-KEYWORD` / `HOST`，策略组占位 `PROXY` | 505 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/QuantumultX/telegram.list`（把 `PROXY` 换成自己的策略组名） |
| [Egern/](Egern/) | Egern | `.yaml`，`rules:`，每条带 `,PROXY` | 505 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Egern/telegram.yaml`（把 `PROXY` 换成自己的策略组名） |

共 505 个服务，9,500 条规则（Loon 原版；其余四种因格式原因各少 1 条，见下）。

举例：`telegram`、`youtube`、`netflix`、`disneyplus`、`spotify`、`apple`、`google`、`facebook`、`instagram`、`whatsapp`、`twitter`、`tiktok`、`openai`、`claude`、`gemini`、`github`、`muse`、`zalo`、`bilibili`、`steam`、`microsoft`、`amazon`、`paypal`、`chatgpt` 类 AI 规则等，完整列表见各目录。

## 格式说明

- **Loon**：原版，`DOMAIN-SUFFIX,域名`、`IP-CIDR,网段,no-resolve`，不带策略组那一列。
- **Clash**：`payload:` + `  - DOMAIN-SUFFIX,域名`，可直接作 rule-provider。
- **Surge**：与 Loon 相同，但 IP 行去掉 `,no-resolve`（Surge 不支持该后缀）。
- **Quantumult X**：域名规则转为 `HOST-SUFFIX` / `HOST-KEYWORD` / `HOST`，每条末尾加 `,PROXY`（占位策略组，请改成自己的）。
- **Egern**：`rules:` + `  - DOMAIN-SUFFIX,域名,PROXY`，IP 行 `,PROXY,no-resolve`（占位策略组，请改成自己的）。

格式转换时唯一删掉的规则：`tiktok.list` 里的一条 `USER-AGENT,TikTok*`（Clash / Surge / QX / Egern 的规则集都不支持 USER-AGENT 类型，文件里已留注释）。其余 9,499 条规则在四种转换版里全部保留。

## 来源上游

- [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)（GPL-2.0，转载保留许可证和署名）
- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) / [Loyalsoldier/surge-rules](https://github.com/Loyalsoldier/surge-rules)
- [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules)
- [SukkaW/Surge](https://github.com/SukkaW/Surge)
- [luestr/ShuntRules](https://github.com/luestr/ShuntRules)、[Peng-YM/Loon-Gallery](https://github.com/Peng-YM/Loon-Gallery) 等，见各文件头

## 监工

Muse 每月检查：上游是否还在更新、raw 链接是否还通、规则是否有大变，失效的去掉或标注；有变化才汇报，无变化不打扰。
