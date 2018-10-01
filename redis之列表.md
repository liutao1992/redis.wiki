# 列表数据结构
key                elements

user:1:message     a ->b ->c ->d -> e

> 支持以下操作:LPUSH(左边进行添加)，LPOP(左边进行弹出)，RPUSH(右边进行添加)，RPOP(右边进行弹出)。llen(计算列表的长度)，lrem(删除列表元素)， 获取列表的子列表(lrange),根据索引获取列表的具体值(lindex).

> 特点: 列表是有序的，可以重复的，可以左右弹出。

# 重要的API

- 添加（rpush）
rpush key value1 value2 ...valueN
从列表右端插入值(1-N个)。其时间复杂度为o(1~n).

lpush key value1 value2 ...valueN
从列表左端插入值(1-N个)。其时间复杂度为o(1~n).

- 插入(insert)
linsert key before|after value newValue
在list指定的值前|后插入newValue。其时间复杂度为o(n).

例如:
在b元素前插入java
`linsert listkey before b java`

在b元素后插入php
`linsert listkey after b php`

- 删除
lpop key
从列表左侧弹出一个item，其时间复杂度为o(1).

比如有个列表listkey元素如下:
a -> b -> c -> d
lpop listkey 命令将会弹出a元素。

rpop key
从列表右侧弹出一个item，其时间复杂度为o(1).

lrem key count value
根据count值，从列表中删除所有value相等的项，其时间复杂度为o(n).
（1）count > ０，从左到右，删除最多count个value相等的项。
（2）count < 0, 从右到在，删除最多Math.abs(count)个value相等的项。
（3）count = 0, 删除所有value相等的项。

```
比如:a -> c -> a -> c -> b -> f:
命令: lrem listkey 0 a,  该命令将会删除所有a元素。
命令: lrem listkey -1 c, 该命令将会删除右边的第一个c元素。
```

ltrim key start end
按照索引范围修剪列表，其时间复杂度为o(n).

例如:
`a-> b ->ｃ-> d -> e -> f`
ltrim listkey 1 4, 该命令将会保留索引1 ~ 4的元素。

- 查
lrange key start end(包含end)
获取列表指定索引范围所有item,其时间复杂度为o(n).

例如:
a -> b ->ｃ-> d -> e ->f
lrange listkey 0 2, 该命令将会获取所以0~2的元素。

lindex key index
获取列表指定索引的item,其时间复杂度为0（n）。
例如：
a -> b ->ｃ-> d -> e ->f
lindex listkey 0, 该命令将获取第一个元素。
lindex listkey -1, 该命令将获取最后一个元素。

- 计算列表长度(llen)
llen key ,计算列表长度。时间复杂度为o(1).

- 改
lset key index newValue
设置列表指定的索引值为newValue，其时间复杂度为o(n).

`a ->ｂ-> c -> d -> e -> f`
lset listkey 2 java, 该命令将c元素改为java。

**提示**
- 如果想实现一个栈的功能，我们可以使用命令: LRUSH + LPOP = Stack
- 如果想实现一个队列的功能，我们可以使用命令: LPUSH + RPOP = Queue
- 如果想实现一个有固定大小的列表，我们可以使用命令: LPUSH + LTRIM = Capped Collection
- 如果想实现一个消息队列，我们可以使用命令：LPUSH + BRPOP = MESSAGE Queue。
 


 



 













 
   

