# 集合

- 特点: 无序，无重复，集合间操作。

# API

- sadd key element
向集合key添加element（如果element已经存在，则添加失败）。其时间复杂度为o(1).

srem key element
将集合key中的element移除掉。其时间复杂度为o(1).

**案例**
集合的key：user:1:follow, value：“music his sports it”

- 使用scard命令计算集合大小
`scard user:1:follow = 4 `

- 使用sismember命令判断it是否存在集合中(1表示存在)
`sismember user:1:follow it = 1`

- 使用srandmember命令从集合中随机挑选count个元素。
`srandmember user:1:follow count = his`

- 使用spop命令从集合中随机弹出一个元素
`spop user:1:follow = sports`

- 使用smembers命令获取集合中所有元素
`smembers user:1:follow = music his sports it`

**注意**
- smembers 返回集合中所有元素并且是无序的，在使用的过程中我们需要注意，如果数据量过大，会造成阻塞。
- spop 是从集合中弹出元素，并且每次只弹出一个。
- srandmember 是不会破坏集合元素的，并且会返回多个元素。 

# 集合间API

**例如**
- 集合1：key1 = user:1:follow. value = 'it, music, his, sports'
- 集合2：key2 = user:2:follow, value = 'it, news, ent, sports'

1. API--sdiff(差集)
`sdiff user:1:follow user:2:follow = music his`

2. API--sinter(交集)
`sinter user:1:follow user:2:follow = it sports`

3. API--sunion(并集) 
`sunion user:1:follow user:2:follow = it music his sports news ent

4. API--sdiff|sinter|suion + store destkey(将差集，交集，并集结果保存在destkey中)

**提示**
- SADD 我们可以做Tagging（标签）
- SPOP/SRANDMEMBER 可以用来做些随机数
- SADD + SINTER 可以用来做社交相关的应用

`



