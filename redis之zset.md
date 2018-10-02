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
`zscore user:1:ranking tom`