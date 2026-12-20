# 奶昔专用 · OpenClash 轻量覆写

本分支保留奶昔（Nexitally）专用 OpenClash 轻量覆写，不是机场节点订阅。通用覆写链接保持不变。

## OpenClash 轻量覆写订阅

```text
https://raw.githubusercontent.com/qjw951215-collab/Apple-ai/nexitally-v2/Nexitally-OpenClash-Lite.ini
```

从覆写模块订阅入口添加，仅绑定奶昔配置；不作为节点订阅。旧的 OpenClash 整表 v2 已停用并从本分支移除；请改用上方轻量版地址。OpenClash 版本只用 `+rules` 前置分流，不替换节点、策略组或规则整表。主配置应保留 `AI` 和 `Apple` 组。启用前停用旧 Siri AI 覆写，避免重复；更新后若启动异常，停用此模块、恢复原有模块并重启。

本模块以通用模块为底稿，补充两条 Siri 精确规则和四条下载直连规则。
