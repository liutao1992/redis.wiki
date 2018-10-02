# 有序集合(zset)

# 有序集合结构
```
key            score（分值）       value
user:ranking     1                kris
                 91               mike
                 200              frank
                 220              chris
                 250              martin
                 251              tom
```

# 集合 Vs 有序集合
- 相同点: 无重复元素
- 不同点: 1. 集合元素是无序的，有序集合元素是有序的;
         2. 集合元素里只有集合元素, 有序集合除了集合元素外，还有分值（分值主要用来排序）  

# 列表 Vs 有序集合
- 相同点: 有序元素
- 不同点: 1. 列表可以有重复元素，有序集合无重复元素。
         2. 列表元素里只有列表元素, 有序集合除了集合元素外，还有分值（分值主要用来排序） 

# API
- zadd key score element（可以是多对）
添加score和element，其时间复杂度为o(logN)

- zrem key element(可以是多个)
删除元素， 其时间复杂度为0（1）。

- zscore key element
返回元素的分数， 其时间复杂度为o(1).

```
user:1:ranking  1     kris
                91    mike
                200   frank
                220   chris
                225   tom

```

**获取tom的元素score**
`zscore user:1:ranking tom`

- zincrby key increScore element
增加或减少元素的分数，其时间复杂度为o(1).

```
user:1:ranking  1     kris
                91    mike
                200   frank
                220   chris
                225   tom

```

**增加mike的元素，在该score的基础上加9，增加后就是100**
`zincrby user:1:ranking 9 mike`

- zcard key
返回元素的总个数，其时间复杂度为o(1).

```
user:1:ranking  1     kris
                91    mike
                200   frank
                220   chris
                225   tom

```

**计算user:1:ranking 总个数**
`zincrby user:1:ranking 5`

- zrange key start end[WITHSCORE]
返回指定索引范围内的升序元素[分值]，其时间复杂度为o(log(n) +　ｍ)．

```
user:1:ranking  1     kris
                91    mike
                200   frank
                220   chris
                225   tom

```

**返回指定索引范围内的升序元素[分值]**
`zrange user:1:ranking 1 3 withscore`

- zrangebyscore key minScore maxScore
返回指定分数范围内的升序元素[分值]，其时间复杂度为o(log(n) +　ｍ)．

```
user:1:ranking  1     kris
                91    mike
                200   frank
                220   chris
                225   tom

```

**返回指定分数范围内的升序元素[分值]**
`zrangebyscore user:1:ranking 90 210 withscore` # 获取到mike,frank元素。

- zcount key minScore maxScore
返回有序集合内在指定分数范围内的个数，其时间复杂度为o(log(n) +　ｍ)．

```
user:1:ranking  1     kris
                91    mike
                200   frank
                220   chris
                225   tom

```

**返回有序集合内指定分数范围内的个数**
`zcount user:1:ranking 200 221` # 结果返回2。

- zremrangebyrank key start end
删除指定排名内的升序元素

```
user:1:ranking  1     kris
                91    mike
                200   frank
                220   chris
                225   tom

```

**删除指定排名内的升序元素**
`zremrangebyrank user:1:ranking 1 2` # 结果排名2，3的元素将被删除。

- zremrangebyscore key minScore maxScore
删除指定分数内的升序元素，其时间复杂度为o(log(n) +　ｍ)．

```
user:1:ranking  1     kris
                91    mike
                200   frank
                220   chris
                225   tom

```

**删除指定排名内的升序元素**
`zremrangebyscore user:1:ranking 90 210` # 结果91元素，200元素将被删除。








