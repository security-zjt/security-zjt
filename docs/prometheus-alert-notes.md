# Prometheus 告警笔记

## 基本链路

- Prometheus 抓取指标并评估告警规则。
- 告警触发后发送到 Alertmanager。
- Alertmanager 负责分组、抑制、静默与通知路由。
- 通知渠道可为邮件、Webhook、聊天工具等。

## 规则编写要点

1. 表达式先在 Prometheus UI 验证。
2. 使用 `for` 避免瞬时抖动误报。
3. 标签保持稳定，区分 severity、team、service。
4. annotations 写清 summary 与 description。
5. 描述里给出排查入口，而不是只报数值。

## Alertmanager 要点

- `group_by` 决定分组标签，模板中 GroupLabels 只含这些标签。
- 需要全部标签时遍历 `.Alerts` 的 Labels。
- `group_wait` 控制首次通知等待。
- `group_interval` 控制同组后续通知间隔。
- `repeat_interval` 控制重复提醒周期。
- inhibit_rules 可用高级别告警抑制低级别告警。

## 排查清单

- 目标是否 up，抓取是否超时。
- 规则是否加载，是否有评估错误。
- Alertmanager 是否收到告警。
- 路由是否匹配到正确 receiver。
- 模板是否能正确渲染。
- 通知渠道凭据与网络是否正常。

## 经验

告警要可行动：收到通知的人应知道影响范围与下一步。
无行动价值的告警应降级为记录或删除。
