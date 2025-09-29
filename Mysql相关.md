# 1, explain命令的各个字段解释
## extra字段的意义是啥
    索引相关
    Using index
    Using index condition
    Using where                                                   ----  中优先级   
    排序相关
    Using filesort  （order by后面的字段需要添加索引）              ----  高优先级   
    Using temporary  （distinct使用覆盖索引优化，避免临时表的产生）  ----  高优先级
    连接相关
    Using join buffer (Block Nested Loop)                         ----- 中优先级
    Using MRR (Multi-Range Read)
    其他
    Impossible WHERE
    Select tables optimized away
    Distinct 
    No tables used