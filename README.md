# proxy-rules

Proxy rules by client — **Loon + Clash + Surge + Quantumult X + Egern**, maintained by Muse.

> 做法：同一个 505 个服务 + 3 个分轨文件，每种客户端一个目录，内容都是从同一批上游规则转换来的，不用再到处找格式。
> 每个文件头都写了来源上游，域名都是从上游实测过的规则里摘的，不是凭空编的。
> 解锁 / 破解类插件只挂链接、不镜像、不背书，涉及 MITM 证书和订阅绕过，用之前自己审。
> 收录时间：2026-11-17。

## 目录

| 目录 | 客户端 | 格式 | 文件数 | 订阅示例 |
| --- | --- | --- | ---: | --- |
| [Loon/](Loon/) | Loon | `.list`，不带策略组 | 508 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Loon/telegram.list`（订阅时 `policy=` 填自己的策略组） |
| [Clash/](Clash/) | Clash / Stash / Mihomo | `.yaml`，`payload:` 规则集 | 508 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Clash/telegram.yaml`（作 rule-provider / RULE-SET 引用） |
| [Surge/](Surge/) | Surge | `.list` 规则集，IP 行无 `,no-resolve` | 508 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Surge/telegram.list` |
| [QuantumultX/](QuantumultX/) | Quantumult X | `.list`，`HOST-SUFFIX` / `HOST-KEYWORD` / `HOST`，策略组占位 `PROXY` | 508 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/QuantumultX/telegram.list`（把 `PROXY` 换成自己的策略组名） |
| [Egern/](Egern/) | Egern | `.yaml`，`rules:`，每条带 `,PROXY` | 508 | `https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Egern/telegram.yaml`（把 `PROXY` 换成自己的策略组名） |

共 505 个服务 + 3 个分轨文件，每种客户端 508 个文件；服务规则 9,500 条（Loon 原版；其余四种因格式原因各少 1 条，见下），分轨规则另计。

## 分轨规则 / Split-track rules

三个新增文件，按测速 / 地区分轨，**不要混着用**：

| 文件 | 内容 | 建议策略 |
| --- | --- | --- |
| `SpeedtestInternational` | 国际 Ookla Speedtest 平台：`fast.com`、`ooklaserver.net`、`speed.cloudflare.com`、`speed.dler.io`、`speedtest.co`、`speedtest.net`、`speedtestcustom.com`（7 条）。已去掉宽泛的 `DOMAIN-KEYWORD,speedtest`，它会把中国测速节点也划进来 | `PROXY`（走国际节点测速） |
| `SpeedtestChina` | 中国 Ookla 测速节点：gist `holotr/speedtestCN` 里 `cc="CN"` 的 83 台服务器全部收录（79 个域名 + 4 个 IP 段 /32），另加 `speedtest.cn`（测速网）。域名用精确 `DOMAIN`，不扩后缀 | `DIRECT`（测本地宽带，别走代理） |
| `CN-REGION` | 中国区：`china.list` 的 584 条中国域名（579 `DOMAIN-SUFFIX` + 5 `DOMAIN-KEYWORD`）+ `GEOIP,CN`，不含 IP 段（GEOIP 已覆盖） | `DIRECT` |

为什么测速要分轨：测速走代理，测出来的是代理节点的速度，不是你家宽带的真实速度。中国节点直连、国际节点走代理，分开才测得准。

## 一键导入 / One-click import

点下面链接直接在对应 App 里导入（Egern 没有可用的单条规则一键导入协议，只能手动复制 Raw 链接，在配置里以 rule_set 引用）。QX 链接里 `tag=` 是导入后的显示名。

| 文件 | 策略 | Loon | Clash | Surge | Quantumult X | Egern |
| --- | --- | --- | --- | --- | --- | --- |
| **SpeedtestInternational** | 国际测速 → `PROXY` | [Loon](loon://import?rules=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FLoon%2FSpeedtestInternational.list) | [Clash](clash://install-config?url=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FClash%2FSpeedtestInternational.yaml) | [Surge](surge:///install-config?url=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FSurge%2FSpeedtestInternational.list) | [QX](quantumult-x:///add-resource?remote-resource=%7B%22filter_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FQuantumultX%2FSpeedtestInternational.list%2C%20tag%3DSpeedtestInternational%22%5D%7D) | 手动导入：`https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Egern/SpeedtestInternational.yaml` |
| **SpeedtestChina** | 中国测速 → `DIRECT` | [Loon](loon://import?rules=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FLoon%2FSpeedtestChina.list) | [Clash](clash://install-config?url=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FClash%2FSpeedtestChina.yaml) | [Surge](surge:///install-config?url=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FSurge%2FSpeedtestChina.list) | [QX](quantumult-x:///add-resource?remote-resource=%7B%22filter_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FQuantumultX%2FSpeedtestChina.list%2C%20tag%3DSpeedtestChina%22%5D%7D) | 手动导入：`https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Egern/SpeedtestChina.yaml` |
| **CN-REGION** | 中国区 → `DIRECT` | [Loon](loon://import?rules=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FLoon%2FCN-REGION.list) | [Clash](clash://install-config?url=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FClash%2FCN-REGION.yaml) | [Surge](surge:///install-config?url=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FSurge%2FCN-REGION.list) | [QX](quantumult-x:///add-resource?remote-resource=%7B%22filter_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FQuantumultX%2FCN-REGION.list%2C%20tag%3DCN-REGION%22%5D%7D) | 手动导入：`https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Egern/CN-REGION.yaml` |

### 任意规则一键导入

上面三种分轨文件之外的 505 个服务文件也可以用同样的协议导入，把 Raw 链接里的文件名换掉就行。以 `telegram` 为例：

| App | 一键导入链接 |
| --- | --- |
| Loon | [导入 telegram](loon://import?rules=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FLoon%2Ftelegram.list) |
| Clash | [导入 telegram](clash://install-config?url=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FClash%2Ftelegram.yaml) |
| Surge | [导入 telegram](surge:///install-config?url=https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FSurge%2Ftelegram.list) |
| Quantumult X | [导入 telegram](quantumult-x:///add-resource?remote-resource=%7B%22filter_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2Faaronaevum%2Fproxy-rules%2Fmain%2FQuantumultX%2Ftelegram.list%2C%20tag%3Dtelegram%22%5D%7D) |
| Egern | 手动导入：`https://raw.githubusercontent.com/aaronaevum/proxy-rules/main/Egern/telegram.yaml` |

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
