# Stash 自动更新
在 Actions → Update Stash 可手动运行。定时任务按 UTC 20:17 运行，可能延迟。公开仓库连续 60 天无活动时 GitHub 可能停用定时任务，可在 Actions 重新启用。

工作流内嵌 26 条固定 AI 规则。Siri 听写和 Apple 搜索的两条规则在覆写中优先直连。每天重新读取 Apple 和 OpenAI 官方网络文档并合并指定域名范围内的新增条目。额外的第三方域名仅列入运行摘要。未列在固定规则中的动态条目随来源变化。抓取失败时不提交。需要永久增删规则请编辑工作流中的 rules 字符串。AppleIntelligence.yaml 和 AppleAI.sgmodule 同步自动更新。

首次运行成功后，把 Stash.yaml 的内容合并到当前配置，保留已有规则和节点。请将 RULE-SET 行放在宽泛规则及 MATCH 前，AI 必须是现有策略组。已包含的验证、支付等共享域名也会影响其他网站。

## Stash 配置片段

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

## Shadowrocket

在配置的模块页面添加以下地址并启用，路由选择「配置」。确保已有同名节点 🇺🇸 美国01-[中继]。模块只包含分流规则，需在客户端更新模块才能获取新版本。

https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/AppleAI.sgmodule
