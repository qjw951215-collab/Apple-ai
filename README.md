# Stash Apple Intelligence / Siri / ChatGPT 分流规则

Stash overrides for Apple Intelligence, Siri and ChatGPT, with separate AI and Apple routing groups.

**快速入口 / Quick links：** [统一出口](SiriAI.stoverride) · [基础版](AppleAI.stoverride) · [Shadowrocket 对应版](https://github.com/qjw951215-collab/Shadowrocket-AI)


在主配置中保留名为 `AI` 和 `Apple` 的两个策略组，分别选择节点。覆写只引用这两个组，不添加节点。**两种覆写只启用一种。**

| 请求 | [统一出口](SiriAI.stoverride) | [基础版](AppleAI.stoverride) |
| --- | --- | --- |
| Siri 基础语音、听写及 Apple 搜索 | `AI` | `DIRECT` |
| Apple 云端计算、ChatGPT | `AI` | `AI` |
| iCloud、App Store、Apple Music、系统更新 | `Apple` | `Apple` |
| 其他未匹配流量 | 主配置 | 主配置 |

## 使用现有订阅

已订阅的用户在 Stash 的 **覆写** 页面手动更新当前覆写一次，重新载入配置。仅刷新远程 AI 规则集无法加载新增的 Apple 规则。策略组名称要与上表一致。以后换节点只需在对应组里选择。

**统一出口**（Siri 与 GPT 扩展）

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/SiriAI.stoverride
```

**基础版**（Apple Intelligence & OpenAI）

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/AppleAI.stoverride
```

首次使用时，进入 **覆写 → ＋ → 从 URL 添加**，粘贴所选地址并启用规则模式。让覆写优先于主配置中的通用 Apple、地区分流和 `MATCH` 规则。手动合并基础版可使用 [Stash.yaml](Stash.yaml)，避免重复启用覆写。

## 检查分流

在连接记录中查看实际命中的策略。两版都先匹配 AI 规则集，再匹配普通 Apple 域名。基础版在最前面保留两条直连规则。

- `apple-relay.apple.com`、`api.openai.com` 和 `chatgpt.com` 应走 `AI`。
- `gateway.icloud.com`、`apps.apple.com`、`music.apple.com` 和 `updates.cdn-apple.com` 应走 `Apple`。
- `guzzoni.apple.com` 和 `*.smoot.apple.com` 在统一出口版走 `AI`，在基础版直连。统一出口版还将 `*.siri.apple.com` 和地区判断请求 `gspe1-ssl.ls.apple.com` 交给 `AI`。

如果 `Apple` 组使用代理，照片同步、备份和系统更新可能消耗较多流量。若组内提供 `DIRECT`，可选它让普通 Apple 服务直连。两版的部分验证和支付域名也由其他网站共用。

## 更新

Stash 每 24 小时刷新 AI 规则集。[工作流](.github/workflows/stash.yml) 计划每天北京时间 04:17 检查 Apple 和 OpenAI 官方文档，合并允许范围内的新域名，去除后缀已覆盖的规则。基础版使用 [AppleIntelligence.yaml](AppleIntelligence.yaml)，统一出口版再合并 [SiriAI-base.list](SiriAI-base.list) 生成 [SiriAI.yaml](SiriAI.yaml)。抓取或校验失败时保留上一版。

[运行记录](https://github.com/qjw951215-collab/Apple-ai/actions/workflows/stash.yml) · [来源校验](source-check.md)


## 支持与反馈 / Support

如果项目对你有帮助，欢迎在仓库右上角点击 ⭐ Star，方便之后找到更新。If this project helps, consider starring it. [反馈问题 / Issues](https://github.com/qjw951215-collab/Apple-ai/issues) 时请不要附上账号、密码或私有订阅地址。

**相关项目 / Related projects：** [Shadowrocket-AI](https://github.com/qjw951215-collab/Shadowrocket-AI) · [Shadowrocket-Stash-AdBlock](https://github.com/qjw951215-collab/Shadowrocket-Stash-AdBlock) · [Stash-Cards](https://github.com/qjw951215-collab/Stash-Cards)
