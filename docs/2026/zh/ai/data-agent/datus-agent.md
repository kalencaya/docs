# Datus agent

特点：

1. 接入 [Apache Ossie](https://ossie.apache.org/)。通过 [Dosi](https://dosi.datus.ai/zh/)（未开放源代码，开放编译包）实现语义 -> SQL，而不是通过大模型读取语义通过 NL2SQL 生成，保证语义 -> SQL 结果的可控。同时在分析指标趋势时（如查看销售额最近 1 个月为何下降？）进行维度下钻，保证维度下钻 SQL 不会遗漏指标中某个过滤条件

## 参考链接

1. [Datus-agent](https://github.com/Datus-ai/Datus-agent)。[文档](https://docs.datus.ai/zh/0.4/)
