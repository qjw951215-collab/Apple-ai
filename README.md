# OpenClash 与 Stash 分流规则 · Apple Intelligence、Siri 和 ChatGPT

请按客户端复制对应的覆写链接。保留原有节点订阅，确保主配置中有 `AI` 和 `Apple` 两个策略组（区分大小写），并使用规则模式。

## OpenClash 覆写模块订阅

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/openclash/OpenClash.ini
```

1. 打开 **服务 → OpenClash → 运行状态 → 覆写模块**。
2. 选择 **添加新模块 → 订阅链接**，粘贴上方地址。请勿填入节点订阅页面。
3. 保存并启用模块，重启 OpenClash。

适用于支持 `[YAML]` 和 `+rules` 的版本。[查看 OpenClash 详细说明](https://github.com/qjw951215-collab/Apple-ai/tree/openclash#readme)

## Stash 覆写订阅

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/SiriAI.stoverride
```

进入 **覆写 → ＋ → 从 URL 添加**，粘贴上方地址，保存并启用。

已订阅统一出口版的用户可在 **覆写** 页面手动更新一次并重新载入配置。仅刷新远程 AI 规则集无法加载新增的 Apple 规则。从旧版切换时请停用旧覆写，避免规则冲突。

### 奶昔（Nexitally）专用 v2 覆写

以下是独立的奶昔专用覆写，不替换上面的通用链接，也不是节点订阅。只在奶昔配置下启用对应版本，不与旧的 Siri AI 覆写叠加。

- [Stash 订阅链接](https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/nexitally-v2/Nexitally-Apple-v2.stoverride)
- [OpenClash 订阅链接](https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/nexitally-v2/Nexitally-Apple-v2.ini)
- [奶昔专用分支与说明](https://github.com/qjw951215-collab/Apple-ai/tree/nexitally-v2#readme)

换机场时先停用奶昔 v2，再使用上面的通用覆写。整表覆写不会自动合入奶昔后续新增的策略组和规则。

## 检查分流

让覆写优先于主配置中的通用 Apple、地区分流和 `MATCH` 规则。在连接记录中检查实际命中的策略。

| 请求 | 策略 | 示例 |
| --- | --- | --- |
| Siri、听写、Apple 搜索和地区判断 | `AI` | `guzzoni.apple.com`、`*.smoot.apple.com`、`*.siri.apple.com`、`gspe1-ssl.ls.apple.com` |
| Apple 云端计算和 ChatGPT | `AI` | `apple-relay.apple.com`、`api.openai.com`、`chatgpt.com` |
| iCloud、App Store、Apple Music 和系统更新 | `Apple` | `gateway.icloud.com`、`apps.apple.com`、`music.apple.com`、`updates.cdn-apple.com` |
| 其他未匹配流量 | 主配置 | — |

如果 `Apple` 组使用代理，照片同步、备份和系统更新可能消耗较多流量。若组内提供 `DIRECT`，可选它让普通 Apple 服务直连。部分验证和支付域名也由其他网站共用。

## 更新

OpenClash 和 Stash 共用 AI 规则集，每 24 小时刷新一次。[工作流](.github/workflows/stash.yml) 计划每天北京时间 04:17 检查 Apple 和 OpenAI 官方文档，合并允许范围内的新域名，去除后缀已覆盖的规则。工作流将基础规则与 [SiriAI-base.list](SiriAI-base.list) 合并，生成 [SiriAI.yaml](SiriAI.yaml)。抓取或校验失败时保留上一版。

[运行记录](https://github.com/qjw951215-collab/Apple-ai/actions/workflows/stash.yml) · [来源校验](source-check.md)


## 支持与反馈 / Support

如果项目对你有帮助，欢迎在仓库右上角点击 ⭐ Star，方便之后找到更新。If this project helps, consider starring it. [反馈问题 / Issues](https://github.com/qjw951215-collab/Apple-ai/issues) 时请不要附上账号、密码或私有订阅地址。

**相关项目 / Related projects：** [Shadowrocket-AI](https://github.com/qjw951215-collab/Shadowrocket-AI) · [Shadowrocket-Stash-AdBlock](https://github.com/qjw951215-collab/Shadowrocket-Stash-AdBlock) · [Stash-Cards](https://github.com/qjw951215-collab/Stash-Cards)
