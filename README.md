# OpenClash · Siri、Apple Intelligence 与 ChatGPT

适用于支持 `[YAML]` 和 `+rules` 的 OpenClash 覆写模块。请保留原来的节点订阅，并确保当前配置已有名为 `AI` 和 `Apple` 的策略组（区分大小写）。模块不会创建策略组或节点。

## 安装

1. 打开 **服务 → OpenClash → 运行状态 → 覆写模块**。
2. 选择 **添加新模块 → 订阅链接**，名称可填 `SiriAI`，粘贴下方地址。请勿填入节点订阅页面。

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/openclash/OpenClash.ini
```

3. 保存并启用模块，使用规则模式，重启 OpenClash。
4. 在连接记录中检查分流。若启动失败，停用模块并重启，检查策略组名称和规则集下载日志。

## 分流和更新

模块将以下规则插入原规则之前，其他流量继续按原配置处理。

| 优先级 | 流量示例 | 策略组 |
| --- | --- | --- |
| 1 | Siri、Apple Intelligence、ChatGPT（`guzzoni.apple.com`、`chatgpt.com`） | `AI` |
| 2 | iCloud、App Store、Apple Music、系统更新（`apps.apple.com`、`music.apple.com`） | `Apple` |

AI 规则集每 24 小时从 [main 分支](https://github.com/qjw951215-collab/Apple-ai/blob/main/SiriAI.yaml) 刷新，与 Stash 共用。普通 Apple 规则写在模块内，变更后需更新模块并重启。照片同步和系统更新可能消耗大量代理流量，如需直连可在 Apple 组中选择可用的 DIRECT。

[Stash 安装说明](https://github.com/qjw951215-collab/Apple-ai/tree/main)
