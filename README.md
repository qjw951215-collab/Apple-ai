# Stash · Apple Intelligence 与 ChatGPT 分流

本仓库提供 Stash 分流覆写，请保留现有节点和主配置。

| 应用 | Siri 基础语音、听写和 Apple 搜索 | Apple Intelligence 云端请求与 OpenAI |
| --- | --- | --- |
| Stash | 直连 | `AI` 策略组 |

## Stash · 远程覆写

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/AppleAI.stoverride
```

1. 在当前配置中确认有名为 `AI` 的策略组，并在组内选好节点。
2. 打开 **覆写**，点 **＋**，选择从 URL 添加，粘贴上面的地址。
3. 保存并启用覆写，使用规则模式连接。已手动写入同一套规则时，请只保留一种导入方式。

覆写每 24 小时拉取一次 AI 规则集。如果直连规则或策略组名称发生变化，请在覆写列表中更新覆写。

<details>
<summary>可选方式 · 手动合并 Stash 配置</summary>

将 [Stash.yaml](Stash.yaml) 中的内容合并到已有的同名字段，保留原有节点和规则。将下面三条规则按顺序放在通用 Apple 规则及 `MATCH` 前面。[AppleIntelligence.yaml](AppleIntelligence.yaml) 只包含 AI 域名，不包含 Siri 直连规则。

~~~yaml
rule-providers:
  AppleAI:
    behavior: classical
    url: https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/AppleIntelligence.yaml
    interval: 86400
rules:
  - DOMAIN,guzzoni.apple.com,DIRECT
  - DOMAIN-SUFFIX,smoot.apple.com,DIRECT
  - RULE-SET,AppleAI,AI
~~~

</details>

## 如何检查分流

分别询问 Siri 天气、打开 ChatGPT，然后在应用的连接记录中查找实际出现的域名。

- `guzzoni.apple.com` 和 `*.smoot.apple.com` 在 Stash 中应显示 `DIRECT`。
- `chatgpt.com` 和 `apple-relay.apple.com` 应使用`AI` 策略组。

如果结果不符，请检查当前配置、覆写的启用状态，以及是否有更早匹配的规则。部分验证和支付域名由多个网站共用，其他网站访问这些域名时也会使用相同的 AI 路由。

## 仓库更新机制

[查看运行记录](https://github.com/qjw951215-collab/Apple-ai/actions/workflows/stash.yml) · [查看工作流](.github/workflows/stash.yml)

GitHub Actions 计划每天北京时间 04:17 检查 Apple 和 OpenAI 官方网络文档，实际运行可能延迟。工作流保留 26 条固定 AI 规则，合并指定域名范围内的新增条目，额外的第三方域名仅列入运行摘要。动态条目随来源变化。抓取失败时保留上一版。

有变化时发布 `AppleIntelligence.yaml`。永久增删固定规则请修改工作流中的 `rules` 列表。公开仓库连续 60 天无活动时，GitHub 可能停用定时任务，维护者可在 **Actions → Update Stash** 重新启用或手动运行。

## 可选覆写 · Siri 和 ChatGPT 统一出口

如果普通 Apple 服务直连后 Siri 或 ChatGPT 扩展报错，可停用原版 AppleAI 覆写，再单独导入以下版本。两版只启用一个。

~~~
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/SiriAI.stoverride
~~~

将 AI 组指定到可用节点。让本覆写的规则优先于通用 Apple 规则。语音、听写、部分 Spotlight 和 Safari 搜索也会使用 AI 出口。普通 iCloud 与 App Store 流量沿用主配置。检查连接记录中 guzzoni.apple.com、seed.siri.apple.com 和 apple-relay.apple.com 的实际出口。旧版用户请一次性刷新 SiriAI.stoverride，确认远程地址以 SiriAI.yaml 结尾。此后 Stash 按 24 小时间隔刷新整份规则。工作流将 SiriAI-base.list 和云端规则合并到 SiriAI.yaml，抓取或校验失败时不发布。固定规则不会随官方文档自动删除。新增第三方域名仍需审核。参见[每月来源校验记录](source-check.md)。若效果不佳，停用本版并恢复原覆写及原策略选择。

统一出口版还将 `gspe1-ssl.ls.apple.com` 交给 AI 组。这项地区判断请求可能影响其他 Apple 服务。排查时请在连接记录中确认它和 `apple-relay.apple.com` 实际走了 AI 出口。
