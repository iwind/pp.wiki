## 控制器
`pp`中接收用户动态请求的类叫控制器，每个控制器把一组相同对象操作的方法（成为“动作”）组织在一起。

## 创建控制器
可以在 *mvc/controllers/* 目录下创建一组控制器：
~~~
mvc/
	controllers/
		index.php
		user.php
user.mvc/
	controllers/
		index.php
~~~

注意，我们的控制器文件都是小写的文件名，以方便阅读。

创建完控制器文件后，就可以创建控制器类：
~~~php
<?php

namespace mvc\controllers;

use pp\Controller;

class IndexController extends Controller {
	public function doIndex() {
		echo "i am index";
	}

	public function doSearch() {
		echo "i am search";
	}
}

?>
~~~

其中命名空间为`mvc\controllers`，如果是在`user.mvc`模块下，则命名空间为`user\mvc\controllers`，如果`controllers`下有多级目录，命名空间里也要带上，比如`mvc\controllers\user\orders`。

控制器名称和控制器文件名对应，且直接或间接继承自`pp\Controller`类。

其中`doXxx()`等方法称为动作，动作对应的方法均以`do`开头，一般会把相关的动作放在同一个控制器中。

##访问控制器
可以通过以下规则访问控制器：
~~~
/@模块名/控制器名称/动作名
~~~
如果是`mvc`目录下，则不需要带模块名。

比如：
~~~
/user/index  #访问UserController的index动作
/user/index/search  #访问user目录下的IndexController的search动作
/@user/index/search #访问user.mvc模块下的IndexController的search动作
~~~

如果想支持更好看的URL，比如`/user/search/1`，可以使用[路由](MVC-Router)来配置。

## 显示视图
可以使用`display()`显示对应的视图，具体请参考[视图](MVC-View)。

##动作返回值
动作如果返回不同类型的值，会自动触发不同的输出。

### 200
如果返回200数字或字符串，则会输出一个JSON：
~~~json
{"code":200,"message":null,"now":1481348579.7579,"debug":false,"data":null}
~~~

### 错误代号4xx
如果返回`4xx`数字，比如`404`、`406`，则直接调用`40x`的错误页面。

### 错误代号5xx
如果返回`5xx`数字，比如`505`、`506`，则直接调用`50x`的错误页面。

### 字符串
如果是返回非错误代号的字符串，则直接输出此字符串。

### 数组
如果返回一个数组，则直接转换为JSON字符串后再输出。

### View对象
如果直接返回一个`View`类的实例对象，则在动作执行时，直接调用该对象的`display()`方法。

## miss()方法
如果请求的动作没有在控制器中定义的话，`pp`框架会抛出异常，也可以定义一个`miss()`方法来接收该控制器中没有定义的动作请求：
~~~php
class IndexController extends Controller {
	public function miss() {
		echo "I am miss";
	}
}
~~~

这时候再访问一些没有定义的动作，比如：
~~~
/index/search
/index/find
~~~
都会调用`miss()`方法。

## 事件
可以利用事件对动作进行拦截，实现自己的访问控制。

### onBefore()
在所有动作执行前都会先调用`onBefore()`。

### onAfter()
在所有动作执行后都会调用`onAfter()`。

## 跳转
可以使用`pp_go()`函数来跳转到别的动作上：
~~~php
//跳转到当前控制器的index动作上
pp_go(".index");

//跳转到同个模块下的user控制器的index动作上，并传递参数
pp_go("@.user.index", [ "user_id" => 1024 ]);
~~~

`pp_go()`第三个参数还可以在跳转后的URL上加上锚点：
~~~php
pp_go(".index", [], "#tab");
~~~
