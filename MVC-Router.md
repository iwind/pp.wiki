## 路由
`pp`提供了路由功能，可以将一个或一组URL映射到对应的控制器动作上。

## 配置
如果在`mvc`目录下的控制器，可以在`web/configs/router.php`配置：
~~~php
<?php

return [
	"/about-us" => [
		"action" => "aboutus"
	],
	"/join-us" => [
		"action" => "joinus"
	],

	"/qrcode/share/:product_id" => [
		"action" => "qrcode.share"
	],
	...
]

?>
~~~

如果在`模块名.mvc`下，要把`router.php`放入到对应的目录下的`configs`目录中，比如：
~~~
web/
   user.mvc/
      configs/
         router.php
      controllers/
      public/
~~~

如果路由配置在某个模块下，在配置中可以移除模块名：
~~~php
<?php

return [
	"/coupon/:id" => [
		"action" => "@.coupons.page"
	],
	"/feed/:id" => [
		"action" => "@.feeds.article"
	],
	...
];

?>
~~~
其中`@`表示当前模块，当然也可以把`@`改成别的模块，比如`@shopping.coupons.page`。

## 规则
`pp`支持以下路由配置规则：
* 规则1:"路径规则"，如："/route/:id"
* 规则2:"路径规则" => "另外一个路径规则"，如："/route/:id" => "/route/another/:id"
* 规则3:"路径规则" => [ 配置1, 配置2, ... ]，如： "/route/:id" => [ "action" => "route.index" ] 

路由中的`:xxx`可以定义变量。

其中规则1相当于：
~~~php
[
    "action" => "route"
]
~~~

规则2相当于：
~~~php
[
    "action" =. "/route/another"
]
~~~

## 配置
每个路由规则可以对应一个配置，可选的配置项为：
* `action` - 该路由对应的动作
* `params` - 附加的参数列表，是一组键值对，可以在动作中用`x()`、`xi()`、`xn()`等函数获取
* `get`、`post`、`put`、`delete` - HTTP请求方法对应的动作，此配置选项让不同的请求方法可以指向不同的动作来处理
* `validate` - 校验函数，该函数接收路由中的参数值作为参数，用来判断该路由规则是否有效，如果该函数返回`false`，则跳过此规则；注意，如果返回null或者0之类的值，则跟true一样的处理，不会跳过此规则

### 配置示例
~~~php
<?php

return [
	"/quick/pay/:shop_id" => [
		//GET|POST等请求默认调用的方法
		"action" => "@.quick",

		//PUT等请求会调用的方法
		"put" => "@.quick.put",

		//校验
		"validate" => function (array $params) {
			//只有店铺ID为数字的时候才会有效；否则跳过
			if (!preg_match("^/\\d+/$", $params["shop_id"])) {
				return false;
			}
		}
	]
];

?>
~~~

其中除了`action`之外其余的配置选项都是可选的。