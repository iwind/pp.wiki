##路由
`pp`提供了路由功能，可以将一个或一组URL映射到对应的控制器动作上。

##配置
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

##规则
`pp`支持以下路由配置规则：
[以下内容需要完善]