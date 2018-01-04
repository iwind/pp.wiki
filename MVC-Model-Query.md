## 查询
通过模型构造查询：
~~~php
$query = 模型类::query();
~~~

其中的`模型类`是继承自`Model`的类，比如：
~~~
$query = User::query();
~~~

## 查询条件
构造`$query`后，可以支持以下的查询方法：

### `state($state)` - 设置状态查询
相当于：
~~~php
attr("state", $state)
~~~

示例：
~~~php
$exists = User::query()
	->state(1)
	->exist();
~~~

### `result(... $fields)` - 设置查询要返回的字段
示例：
~~~php
$user = User::query()
	->result("id", "id_name", "avatar_file_id")
	->find()
~~~

### `resultPk()` - 设置返回主键字段值
示例：
~~~php
$userId = User::query()
	->attr("mobile", $mobile)
	->state(User::STATE_ENABLED)
	->resultPk()
	->findCol(0);
~~~

### `attr($name, $value) ` - 设置查询的字段
示例：
~~~php
$user = User::query()
	->attr("mobile", $mobile)
	->find();	
~~~

### `attrs(array $attrs)` - 设置一组查询的字段

### `where($where, ... $appends)` - 设置where条件
示例：
~~~php
$users = User::query()
	->where("logined_at>0")
	->findAll();	
~~~

### `between($value, $min, $max)` - 设置between条件
示例：
~~~php
$users = User::query()
	->attr("user_id", $userId)
	->attr("community_id", $communityId)
	->between(new Expression("created_at"), strtotime("today"), strtotime("tommorrow"))
	->findAll();
~~~

### `pk(... $pks)` - 设置要查询的主键值
示例：
~~~php
$user = User::query()
	->pk($userId)
	->result("age")
	->findCol(0);
~~~

### `like($attr, $expr)` - 设置like查询条件
示例：
~~~php
$users = User::query()
	->like("name", $keyword)
	->findAll();
~~~

### `group($group, $order = null) ` - 设置Group查询条件

### `having($cond)` - 设置Having条件

### `asc($field = null)` - 设置正序

### `desc($field = null)` - 设置倒序

### `order($orders)` - 设置一组排序条件

### `limit($limit)` - 设置Limit条件，同size()

### `offset($offset)` - 设置偏移量

### `join($model, $type = null, $on = null)` - 设置单个联合查询条件

### `joins(array $joins)` - 设置一组联合查询条件

### `hasJoins()` - 判断是否有联合查询条件

### `filter(callable $callback)` - 设置过滤函数

### `map($callback)` - 设置map函数

### `partitions(... $partitions)` - 指定分区

### `lock($type = self::LOCK_FOR_UPDATE) ` - 设置行锁定

### `sqlCache($bool = true)` - 是否开启SQL缓存


## 执行查询

### `findOne($pk = null) ` - 查询数据，返回数组

### `find($pk = null)` - 查询数据，返回模型对象

### `findx($paramName = "id")` - 根据某个请求参数值进行查询

### `findAll($returnArray = false)` - 查询一组数据

### `findCol($default = null, $colIndex = 0)` - 查询单个字段值

### `exist()` - 判断记录是否存在

### `count($attr = null)` - 执行COUNT查询

### `sum($attr, $default = 0)` - 执行SUM查询

### `min($attr, $default = null)` - 执行MIN查询

### `max($attr, $default = null)` - 执行MAX查询

### `avg($attr, $default = 0)` - 执行AVG查询

### `exec()` - 执行查询

### `replace(array $fields = [])` - 执行REPLACE

### `insert(array $fields = [])` - 执行INSERT

### `save(array $fields = [])` - 执行UPDATE

### `delete()` - 执行DELETE

### `insertOrSave(array $insertingFields, array $replacingFields)` - 插入或更改

### `lastId()` - 取得最后插入的数据ID