# Stash · Apple Intelligence 与 ChatGPT 分流

两种覆写共用 `AI` 策略组。**只启用一种。** 已订阅的用户保留原地址，Stash 每 24 小时刷新规则集。

| 覆写 | Siri 语音、听写与 Apple 搜索 | Apple 云端计算与 ChatGPT |
| --- | --- | --- |
| [统一出口](SiriAI.stoverride) | `AI` | `AI` |
| [基础版](AppleAI.stoverride) | `DIRECT` | `AI` |

## 订阅

**统一出口**（Siri 与 GPT 扩展）

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/SiriAI.stoverride
```

**基础版**（Apple Intelligence & OpenAI）

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/AppleAI.stoverride
```

1. 在当前配置的 `AI` 策略组里选好节点。
2. 进入 **覆写 → ＋ → 从 URL 添加**，粘贴所选地址，保存并启用。
3. 使用规则模式，让覆写规则排在通用 Apple 规则和 `MATCH` 前面。手动合并基础版时请使用 [Stash.yaml](Stash.yaml)，避免同时启用覆写。

## 检查分流

在连接记录中查看 `guzzoni.apple.com` 和 `*.smoot.apple.com`，它们应按上表分流。两版的 `apple-relay.apple.com`、`api.openai.com` 和 `chatgpt.com` 均走 `AI`。

统一出口版还代理 `*.siri.apple.com` 和地区判断请求 `gspe1-ssl.ls.apple.com`，可能影响其他 Apple 服务。普通 iCloud 和 App Store 流量沿用主配置。两版的部分验证和支付域名也由其他网站共用。

## 更新

[工作流](.github/workflows/stash.yml) 计划每天北京时间 04:17 检查 Apple 和 OpenAI 官方文档，合并允许范围内的新域名，去除后缀已覆盖的规则。基础版使用 [AppleIntelligence.yaml](AppleIntelligence.yaml)，统一出口版再合并 [SiriAI-base.list](SiriAI-base.list) 生成 [SiriAI.yaml](SiriAI.yaml)。抓取或校验失败时保留上一版。

[运行记录](https://github.com/qjw951215-collab/Apple-ai/actions/workflows/stash.yml) · [来源校验](source-check.md)
