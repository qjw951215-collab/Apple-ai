# 奶昔专用 · Apple 分流 v2

本分支是奶昔（Nexitally）专用的整表覆写，不是机场节点订阅。其他机场不要启用。本分支不影响已有通用覆写链接。

## Stash 覆写订阅

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/nexitally-v2/Nexitally-Apple-v2.stoverride
```

在覆写中从 URL 添加，仅应用于奶昔配置，不与旧 Apple AI 覆写叠加。
## OpenClash 覆写订阅

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/nexitally-v2/Nexitally-Apple-v2.ini
```

从覆写模块订阅入口添加，仅绑定奶昔配置；不作为节点订阅。

`AI` 保持可用的代理，`Apple` 跟随 `AI`。`Apple-Download` 可选择直连或走 Apple；`iCloud-Content-Test` 默认走 Apple，仅涵盖一个内容主机。整表替换策略组和分流规则，机场新增组或规则不会自动合入；节点改名时可能需要重新生成覆写。停用覆写即可回退。文件不包含机场订阅凭据或节点配置。

Stash 的 Siri 由使用者本地确认正常；OpenClash 是同规则的格式适配，未在使用者路由器实测。

## 国内直连补充

国内直连域名来源：[Shadowrocket-CN](https://github.com/qjw951215-collab/Shadowrocket-CN)（快照 `79e329b`）。新增 4473 条域名后缀直连，仅排在原分流规则之后、`MATCH` 前面。重复与已知冲突项已跳过，保留原有 `GEOIP,CN` 和 Siri、OpenAI、Apple 分流。该快照不会自行同步上游。
