# 集合处理

集合A:[a, b, b, c]
集合B:[a, e, f]

## 交集
`Collection<String> union = CollectionUtils.union(listA, listB);`

`交集结果：[a]`

## 并集
`Collection<String> union = CollectionUtils.union(listA, listB);`

`并集结果：[a, b, b, c, e, f]`

## 交集的补集
`Collection<String> disjunction = CollectionUtils.disjunction(listA, listB);`

`交集的补集结果   ：[b, b, c, e, f]`

## 差集(集合相减)
`Collection<String> subtract = CollectionUtils.subtract(listA, listB);`

`差集(集合相减)结果   ：[2, 3, 4]`

`Collection<String> subtract = CollectionUtils.subtract(listB, listA);`

`差集(集合相减)结果   ：[5, 6]`

# MySQL 查询包含了指定字段的表
`select distinct TABLE_NAME from information_schema.`COLUMNS` where COLUMN_NAME='col_name1' and TABLE_SCHEMA='db_1'  `

# List To Array
`String[] array=list.toArray(new String[list.size()]);`

# Array To List
`1、List<String> list = new ArrayList<String>(Arrays.asList(array));`
`2、List<String> list = new ArrayList<String>(array.length);`
   `Collections.addAll(list, array);`

# My SQL中的PRIMARY KEY、KEY、UNIQUE KEY的区别
* PRIMARY KEY  主键索引，主键约束
* KEY 普通索引，可以重复
* UNIQUE KEY 唯一索引，唯一约束

# List分批
`List<List<String>> codesbatch= Lists.partition(codes, 100)`

# 事务提交后处理，防止异步任务调用的时候，访问到的数据还未提交事务
`TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronizationAdapter() {`
    `@SneakyThrows`
    `@Override`
    `public void afterCommit() {`
     `// 事务提交完毕时，触发：fuu`
           `fooService.fuu();`
     `}`
`});`

# @JsonInclude(JsonInclude.Include.NON_NULL)
`属性值为null的不参与序列化`
