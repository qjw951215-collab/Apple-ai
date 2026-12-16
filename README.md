# Apple Intelligence 与 ChatGPT 分流

按你使用的应用复制下方链接。两份订阅只提供分流规则，请保留现有节点和主配置。

| 应用 | Siri 基础语音、听写和 Apple 搜索 | Apple Intelligence 云端请求与 OpenAI |
| --- | --- | --- |
| Stash | 直连 | `AI` 策略组 |
| Shadowrocket（小火箭） | `🇺🇸 美国01-[中继]` 节点 | `🇺🇸 美国01-[中继]` 节点 |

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

## Shadowrocket · 远程模块

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/AppleAI.sgmodule
```

1. 确认节点列表里有 `🇺🇸 美国01-[中继]`，国旗、空格和方括号都要一致。
2. 打开 **配置 → 模块**，点 **＋**，粘贴上面的地址，保存并启用。
3. 回到首页，将 **全局路由** 设为 **配置**，重新连接。

要获取最新规则，请在模块列表更新该模块。模块无需安装证书或开启 HTTPS 解密。

## 如何检查分流

分别询问 Siri 天气、打开 ChatGPT，然后在应用的连接记录中查找实际出现的域名。

- `guzzoni.apple.com` 和 `*.smoot.apple.com` 在 Stash 中应显示 `DIRECT`，在 Shadowrocket 中应走 `🇺🇸 美国01-[中继]`。
- `chatgpt.com` 和 `apple-relay.apple.com` 应使用上表中的策略组或节点。

如果结果不符，请检查当前配置、覆写或模块的启用状态，以及是否有更早匹配的规则。部分验证和支付域名由多个网站共用，其他网站访问这些域名时也会使用相同的 AI 路由。

## 仓库更新机制

[查看运行记录](https://github.com/qjw951215-collab/Apple-ai/actions/workflows/stash.yml) · [查看工作流](.github/workflows/stash.yml)

GitHub Actions 计划每天北京时间 04:17 检查 Apple 和 OpenAI 官方网络文档，实际运行可能延迟。工作流保留 26 条固定 AI 规则，合并指定域名范围内的新增条目，额外的第三方域名仅列入运行摘要。动态条目随来源变化。抓取失败时保留上一版。

有变化时同步发布 `AppleIntelligence.yaml` 和 `AppleAI.sgmodule`。永久增删固定规则请修改工作流中的 `rules` 列表。公开仓库连续 60 天无活动时，GitHub 可能停用定时任务，维护者可在 **Actions → Update Stash** 重新启用或手动运行。
