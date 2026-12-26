# Alertmanager 模板笔记

## 模板文件

- 在配置中用 templates 指定模板文件路径或通配符。
- 模板文件用 define 定义命名模板。
- receiver 中用 template 引用命名模板。
- Docker 部署时确认文件已挂载进容器。

## 常用变量

- `.Status`：firing 或 resolved。
- `.GroupLabels`：分组标签。
- `.CommonLabels`：组内共同标签。
- `.CommonAnnotations`：组内共同注释。
- `.Alerts`：告警列表，可遍历全部标签。
- `.ExternalURL`：Alertmanager 外部地址。

## 编写要点

1. 标题包含级别与告警名。
2. 正文包含影响、开始时间与排查入口。
3. 链接不要重复编码，避免双重转义。
4. GeneratorURL 是 Prometheus 表达式链接。
5. 需要 Grafana 链接时单独构造 annotation。

## 验证

- 用 amtool check-config 校验配置。
- 查看 Alertmanager 日志中的模板错误。
- 发测试告警确认渲染结果。
- 检查恢复通知是否同样清晰。

## 常见问题

- 标签消失：多半是 group_by 未包含该标签。
- 模板不生效：路径、挂载或命名不一致。
- 链接打不开：external-url 配置错误。
