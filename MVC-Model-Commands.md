## 模型相关命令
`pp`提供了一组命令，可以用来辅助数据库模型的操作。

## `:db.check` - 检查模型是否和数据库同步
可以使用`:db.check`来检查模型是否和数据库同步（主要是字段）：
~~~shell 
bin/pp :db.check
~~~

输出：
~~~
/Users/libai/apps/shop.ppk/web/mvc/models/ClientVersion.php
    - missing table pp_client_versions

/Users/libai/apps/shop.ppk/web/mvc/models/Feedback.php
    - missing table pp_feedbacks
    
/Users/libai/apps/shop.ppk/web/mvc/models/users/UserCoupon.php
   - missing field $reduce
   - missing field $discount
   - missing field $is_read

...
    
[09:03:52]finished, found 164 issues.    
~~~

## `:db.compare` - 对比不同环境的数据库
可以使用`:db.compare 数据库ID1 数据库ID2`来对比不同环境的数据库是否一致：
~~~shell
bin/pp :db.compare dev prod_remote
~~~

要保证要能连接到要对比的数据库。

输出：
~~~
  * table pp_order_items charset utf8mb4_general_ci -> latin1_swedish_ci
  - index pp_order_items.order_id
          ~~~
          {
              "Table": "pp_order_items",
              "Non_unique": "1",
              "Key_name": "order_id",
              "Seq_in_index": "1",
              "Column_name": "order_id",
              "Collation": "A",
              "Sub_part": null,
              "Packed": null,
              "Null": "YES",
              "Index_type": "BTREE"
          }
          ~~~

  * table pp_order_ratings charset utf8mb4_general_ci -> utf8_general_ci
  * change pp_order_ratings.description charset utf8mb4_general_ci -> utf8_general_ci
  * change pp_order_ratings.star decimal(2,1) unsigned DEFAULT "0.0" COMMENT '综合评分' -> tinyint(1) unsigned DEFAULT "0" COMMENT '综合评分' 
  * table pp_order_refund_requests charset utf8mb4_general_ci -> utf8_general_ci
  * change pp_order_refund_requests.description charset utf8mb4_general_ci -> utf8_general_ci
  + field pp_order_refund_requests.error
~~~

其中`*`表示`数据库ID2`修改的数据表、字段或索引，`-`表示`数据库ID2`要删除的数据表、字段或索引，`+`表示`数据库ID2`要增加的数据库、字段或索引。

### 对比项目配置
可以在`db.php`中使用`compare`来设置除了表、字段之外还要对比的项目：
~~~
<?php

return [
	"default" => [
		...
	],
	"compare" => [
		"charset", "events", "indexes", "triggers", "functions", "procedures"
	],
~~~

其中：
* `charset` - 对比字符集
* `events` - 对比事件
* `indexes` - 对比索引
* `triggers` - 对比触发器
* `functions` - 对比函数
* `procedures` - 对比存储过程

## `:db.schema` - 导出数据库定义
可以使用`bin/pp :db.schema [数据库ID]`来导出数据库定义：
~~~shell
bin/pp :db.schema #导出默认数据库
bin/pp :db.schema db_shops  #导出db_shops
~~~

执行后输出：
~~~
[09:38:23]dump to /data/dump.sql ...
[09:38:23]finished
~~~

执行成功后可以在`data/dump.sql`找到已经导出的内容：
~~~sql
-- MySQL dump 10.13  Distrib 5.6.23, for osx10.8 (x86_64)
--
-- Host: 127.0.0.1    Database: db_shops
-- ------------------------------------------------------
-- Server version	5.6.23

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
...

--
-- Table structure for table `pp_acl_menus`
--

DROP TABLE IF EXISTS `pp_acl_menus`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `pp_acl_menus` (
...
)
~~~

## `:db.dump` - 导出数据库
可以使用`:db.dump [数据库ID]`来导出数据库，包括数据表定义和数据：
~~~
bin/pp :db.dump #导出默认数据库
bin/pp :db.dump db_shops  #导出db_shops
~~~

执行后输出：
~~~
[09:38:23]dump to /data/dump.sql ...
[09:38:23]finished
~~~

执行成功后可以在`data/dump.sql`找到已经导出的内容：
~~~sql
-- MySQL dump 10.13  Distrib 5.6.23, for osx10.8 (x86_64)
--
-- Host: 127.0.0.1    Database: db_shops
-- ------------------------------------------------------
-- Server version	5.6.23

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
...

--
-- Table structure for table `pp_acl_menus`
--

DROP TABLE IF EXISTS `pp_acl_menus`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `pp_acl_menus` (
...
)

LOCK TABLES `pp_admin_logs` WRITE;
/*!40000 ALTER TABLE `pp_admin_logs` DISABLE KEYS */;
INSERT INTO `pp_admin_logs` VALUES (1,3,'product:2245','通过审核',1474625515),(2,3,'product:2099','通过审核',1474625589),(3,3,'product:2101','通过审核',1474625650),(4,3,'product:2097','通过审核',1474625709),(5,3,'product:2269','通过审核',1474628259),(6,3,'product:2270','通过审核',1474628291),(7,3,'product:1626','通过审核',1474857798),(8,3,'product:1626','通过审核',1474859706),(9,3,'product:1626','通过审核',1474860358),(10,3, ...
~~~

## `:db.gen` - 生成模型
可以使用`bin/pp :db.gen 模型名 [-db=数据库ID]`来生成模型，可以带目录：
~~~shell
bin/pp :db.gen User  #生成pp_users对应的模型
bin/pp :db.gen products.ShopProduct  #生成pp_shop_products对应的模型
bin/pp :db.gen shop.Shop -db=db_shops  #生成pp_shops对应的模型
~~~

执行后输出类似于：
~~~php
[09:51:11]Model 'User' created at '/mvc/models/User.php'

<?php

namespace mvc\models;

/**
 * 用户信息
 */
class User extends \pp\db\Model {
	public static $DB = 'db_shop_users';
	public static $TABLE = '${prefix}users';
	public static $VERSION = "1.0";

	const STATE_DISABLED = 0;
	const STATE_ENABLED = 1;

	public $id;
	public $avatar_file_id;
	public $name;
	public $tel;
	public $mobile;
	public $gender;
	public $email;
	public $password;
	public $count_views;
	public $birthday;
	public $town_id;

	/**
	 * 根据ID查找名称
	 *
	 * @param int $userId 条目ID
	 * @return self
	 */
	public static function findUserName($userId) {
		return self::query()
			->pk($userId)
			->result("name")
			->findCol("");
	}

	public static function enableUser($userId) {
		self::query()
			->pk($userId)
			->save([
				"state" => self::STATE_ENABLED
			]);
	}

	public static function disableUser($userId) {
		self::query()
			->pk($userId)
			->save([
				"state" => self::STATE_DISABLED
			]);
	}

	/**
	 * 查找启用的条目
	 *
	 * @param int $userId 条目ID
	 * @return self
	 */
	public static function findEnabledUser($userId) {
		return self::query()
			->pk($userId)
			->state(self::STATE_ENABLED)
			->find();
	}
}

?>
~~~

能够使用`:db.generate`命令的前提是你已经遵守了模型和数据表的对应规则，即数据表使用复数形式，比如`pp_shops`对应`Shop`、`pp_boxes`对应`Box`（支持`es`等结尾的单词）、`pp_money`对应`Money`（不可数名词）、`pp_categories`对应`Category`（支持`ies`等结尾的单词）。

当然，其中的`pp_`是数据表前缀，可以在`db.php`中设置。

## `:db.info` - 显示当前环境使用的数据库配置
可以使用`bin/pp :db.info`来显示当前环境使用的数据库配置：
~~~shell
bin/pp :db.info
~~~

输出：
~~~
info in JSON format: ... 
===
{
    "default": {
        "db": "shop",
        "prefix": "pp_"
    },
    "compare": [
        "charset",
        "events",
        "indexes",
        "triggers",
        "functions",
        "procedures"
    ],
    "dbs": {
        "shop": {
            "dsn": "mysql:dbname=db_shop;charset=utf8;host=127.0.0.1",
            "username": "root",
            "password": "",
            "options": {
                "12": true,
                "2": 1800
            }
        }
    }
}
===
~~~

## `:db.list` - 列出所有模型
可以用`bin/pp :db.list [关键词]`列出项目中所有的模型：
~~~shell
bin/pp :db.list
bin/pp :db.list users
~~~

输出：
~~~
mvc/
  models/
    models/users/UserCertificateType.php
    users/Coupon.php
    users/User.php
    users/UserAchievement.php
    users/UserAddress.php
    users/UserAlipayAccount.php
    users/UserBankAccount.php
    ...
~~~

##`:db.latest` - 列出最近生成的模型
可以用`bin/pp :db.latest [关键词]`列出项目中所有的模型：
~~~shell
bin/pp :db.latest
bin/pp :db.latest users
~~~

输出：
~~~
mvc/
  models/
    es/ProductTypeDoc.php [Yesterday 23:01:10]
    es/ShopDoc.php [Yesterday 19:15:00]
    products/ProductType.php [Yesterday 16:02:23]
    products/ProductTypePlace.php [Yesterday 19:34:59]
    shops/Shop.php [12:52:23]
~~~

## `:db.rm` - 删除模型
可以使用`bin/pp :db.rm 模型名`来删除某个模型，且需要二次确认：
~~~shell
bin/pp :db.rm Shop
~~~

输出：
~~~
[12:43:23]find model '/Users/libai/apps/shop.ppk/web/mvc/models/shops/Shop.php'
[12:43:23]Are you sure to delete the model? [Y|N]:
Y
[12:45:27]model file 'Shop.php' has been deleted
~~~

## `:db.vi` - 编辑模型
可以使用`bin/pp :db.vi 模型名`来编辑某个模型文件：
~~~shell
bin/pp :db.vi Shop
~~~

输出：
~~~
[12:35:55]find model '/Users/libai/apps/shop.ppk/web/mvc/models/shops/Shop.php'
[12:36:00]quit.
~~~

## `:db.mv` - 移动模型
可以使用`bin/pp :db.mv 模型名 新的模型名`来移动某个模型文件：
~~~shell
bin/pp :db.mv Shop shops.Shop
~~~

输出：
~~~
[12:57:14]find model '/Users/libai/apps/shop.ppk/web/mvc/models/Shop.php'
[12:57:14]moving to '/Users/libai/apps/shop.ppk/web/mvc/models/shops/Shop.php'
[12:57:14]done
~~~

## `:db.secret` - 生成随机字符串
可以使用`bin/pp :db.secret [长度]`来生成随机字符串，默认32位：
~~~shell
bin/pp :db.secret
bin/pp :db.secret 16
~~~

输出：
~~~
0INbnDvDwBXxXAitEGqMo0MfBMCuzngB
OLLlKodyj8Q9BtP1
~~~