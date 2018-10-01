# redia api -- hgetall, hvals, hkeys

* hgetall key
返回hash key对应所有的field和value。 其时间复杂度为o(n).

* hvals key
返回hash key对应所有field的value。其时间复杂度为o(n).

* hkeys key
返回hash key对应所有field。其时间复杂度为o(n).

> 注意:对于数据量较大时，小心使用hgetall。事实上，hash就是一个小型的redis。

**思考**
- 如何更新用户属性？





