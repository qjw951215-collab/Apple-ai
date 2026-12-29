# Stash 分流规则 · Apple Intelligence、Siri 和 ChatGPT

[项目与订阅总目录](https://github.com/qjw951215-collab/OpenClash-Loon-Rules#项目与订阅总目录) / 单项规则 · Stash · [Shadowrocket 版](https://github.com/qjw951215-collab/Shadowrocket-AI)

请复制下方的 Stash 覆写链接。保留原有节点订阅，确保主配置中有 `AI` 和 `Apple` 两个策略组（区分大小写），并使用规则模式。

## Stash 覆写订阅

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/main/SiriAI.stoverride
```

进入 **覆写 → ＋ → 从 URL 添加**，粘贴上方地址，保存并启用。

已订阅统一出口版的用户可在 **覆写** 页面手动更新一次并重新载入配置。仅刷新远程 AI 规则集无法加载新增的 Apple 规则。从旧版切换时请停用旧覆写，避免规则冲突。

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

Stash 的 AI 规则集，每 4 小时计划检查一次。[工作流](.github/workflows/stash.yml) 计划北京时间 00:17、04:17、08:17、12:17、16:17、20:17 检查 Apple 和 OpenAI 官方文档，合并允许范围内的新域名，去除后缀已覆盖的规则。工作流将基础规则与 [SiriAI-base.list](SiriAI-base.list) 合并，生成 [SiriAI.yaml](SiriAI.yaml)。抓取或校验失败时保留上一版。

[运行记录](https://github.com/qjw951215-collab/Apple-ai/actions/workflows/stash.yml) · [来源校验](source-check.md)


## 支持项目 / Support this project

如果这个项目为你节省了时间、解决了实际问题，欢迎自愿请维护者喝杯咖啡，支持项目后续工作，包括 Apple Intelligence、Siri 与 ChatGPT 分流规则的维护与兼容性核对。每一份鼓励都能让持续维护多一份动力。

| 支付宝 | 微信支付 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/qjw951215-collab/Solar-Multi-Model-MCP/main/docs/assets/support/alipay.jpg"><img src="https://raw.githubusercontent.com/qjw951215-collab/Solar-Multi-Model-MCP/main/docs/assets/support/alipay.jpg" alt="支付宝自愿赞赏二维码" width="180"></a> | <a href="https://raw.githubusercontent.com/qjw951215-collab/Solar-Multi-Model-MCP/main/docs/assets/support/wechat.jpg"><img src="https://raw.githubusercontent.com/qjw951215-collab/Solar-Multi-Model-MCP/main/docs/assets/support/wechat.jpg" alt="微信自愿赞赏二维码" width="180"></a> |
| [查看原图](https://raw.githubusercontent.com/qjw951215-collab/Solar-Multi-Model-MCP/main/docs/assets/support/alipay.jpg) | [查看原图](https://raw.githubusercontent.com/qjw951215-collab/Solar-Multi-Model-MCP/main/docs/assets/support/wechat.jpg) |

**赞赏完全自愿。** 本仓库现有免费功能和使用方式保持不变，是否赞赏不影响下载、订阅或更新，也不承诺额外服务。感谢每一位使用、反馈和支持此项目的朋友！

### 反馈与 Star / Feedback

如果项目对你有帮助，欢迎在仓库右上角点击 ⭐ Star，方便之后找到更新。If this project helps, consider starring it. [反馈问题 / Issues](https://github.com/qjw951215-collab/Apple-ai/issues) 时请不要附上账号、密码或私有订阅地址。

**相关项目 / Related projects：** [Shadowrocket-AI](https://github.com/qjw951215-collab/Shadowrocket-AI) · [Shadowrocket-Stash-AdBlock](https://github.com/qjw951215-collab/Shadowrocket-Stash-AdBlock) · [Stash-Cards](https://github.com/qjw951215-collab/Stash-Cards)
