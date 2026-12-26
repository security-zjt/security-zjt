# PromQL 速查

## 基础选择器

- `up`：目标是否存活。
- `up{job="node"}`：按标签过滤。
- `up{job=~"node|api"}`：正则匹配。
- `up{job!="test"}`：排除标签值。

## 常用函数

- `rate(counter[5m])`：每秒平均增长率。
- `increase(counter[1h])`：一小时增量。
- `avg_over_time(gauge[1h])`：窗口平均。
- `sum_over_time(gauge[1h])`：窗口求和。
- `max_over_time(gauge[1d])`：窗口最大值。
- `histogram_quantile(0.95, ...)`：分位数估算。

## 聚合

- `sum by (job) (up)`：按 job 求和。
- `avg without (instance) (metric)`：排除 instance 聚合。
- `topk(5, metric)`：取前五。
- `count by (job) (up == 0)`：统计异常目标。

## 注意事项

1. Counter 用 rate，不要直接看原始值趋势。
2. 窗口至少覆盖几个抓取周期。
3. 子查询步长会采样，不是聚合全部样本。
4. 标签基数过高会增加存储与查询成本。
5. 告警表达式先验证再上线。

## 记录规则

常用复杂查询可预计算为 recording rule，
降低看板与告警评估成本，命名建议包含聚合窗口。
