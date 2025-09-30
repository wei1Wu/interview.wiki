# 1, explain命令的各个字段解释
关键字段：  
###     type    查询方式
* ✅ 优秀: system, const, eq_ref, ref  
* ⚠️ 可接受: range, index_merge  
* 🔴 需要优化: index（全索引扫描）, ALL（全表扫描）  
###     extra  数据处理方式
    索引相关
    Using index
    Using index condition （用到了联合索引的一部分查找，另一部分在索引树上过滤）
    Using where （先走索引查找，然后在服务层过滤， 可以通过联合索引优化到Using index condition）   ----  中优先级   
    排序相关
    Using filesort  （order by后面的字段需要添加索引）              ----  高优先级   
    Using temporary  （distinct使用覆盖索引优化，避免临时表的产生）  ----  高优先级
    连接相关
    Using join buffer (Block Nested Loop)（被驱动表的连接字段上创建索引）                         ----- 中优先级
    Using MRR (Multi-Range Read)
    其他
    Impossible WHERE
    Select tables optimized away
    Distinct 
    No tables used
###     rows   扫描行数
###     key    实际使用的索引
###     filtered 引擎返回的数据100条，过滤后剩下的数据的百分比20，即剩下数据为100*20% = 20条，越低表示引擎的过滤效果越差

#     2， Innodb和Myslam的区别
  事务 <br>
  行锁/表锁  <br>
  外键 <br>
 崩溃恢复 <br>
 count(*) <br>
 聚簇索引和索引数据分离 <br>
 myslam不支持事务，查询的时候不需要通过mvcc，直接从索引找到数据位置，然后读取数据速度更快   

# 3，mysql架构图
![alt](https://cdn.xiaolincoding.com/gh/xiaolincoder/mysql/sql%E6%89%A7%E8%A1%8C%E8%BF%87%E7%A8%8B/mysql%E6%9F%A5%E8%AF%A2%E6%B5%81%E7%A8%8B.png)
## 3.1，一条sql的执行
连接器：建立连接，管理连接、校验用户身份；<br>
查询缓存：查询语句如果命中查询缓存则直接返回，否则继续往下执行。MySQL 8.0 已删除该模块；<br>
解析器：解析SQL，通过解析器对 SQL 查询语句进行词法分析、语法分析，然后构建语法树，方便后续模块读取表名、字段、语句类型；<br>
执行 SQL：执行 SQL 共有三个阶段：<br>
>预处理阶段：检查表或字段是否存在；将 select * 中的 * 符号扩展为表上的所有列<br>
>优化阶段：基于查询成本的考虑， 选择查询成本最小的执行计划；<br>
>执行阶段：根据执行计划执行 SQL 查询语句，从存储引擎读取记录，返回给客户端；<br>

# 4，一行记录的存储
![alt](https://cdn.xiaolincoding.com/gh/xiaolincoder/mysql/row_format/COMPACT.drawio.png)
> 变长列表和NULL列表倒序存放
> compact 紧凑排列（页溢出时存放768前缀+指针） dynamic （页溢出直接存放指针20字节） compressed（压缩整个数据页）