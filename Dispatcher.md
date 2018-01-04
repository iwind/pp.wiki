## 原理
在Nginx的配置中，把所有非静态资源的请求都转发到php-fpm上：
~~~nginx
location / {
	root $PP_ROOT/web/public;
	index index.html index.htm;
	try_files @mvc @fastcgi;
}

location ~ ^/@(?<mvc>\w+)(?<path>/.+)$ {
	root $PP_ROOT/web/$mvc.mvc/public;
	try_files $path @fastcgi;
}

location @mvc {
	root $PP_ROOT/web/mvc/public;
	try_files $uri @fastcgi;
}

location @fastcgi {
	root $PP_ROOT;
	fastcgi_pass 127.0.0.1:9000;
	fastcgi_index "";
	fastcgi_param SCRIPT_FILENAME  $PP_ROOT/web/scripts/dispatch.php;
	fastcgi_hide_header X-Powered-By;
	fastcgi_read_timeout 120s;
	include fastcgi_params;
}
~~~
其中，可以看到，当静态资源找不到时，就会把请求转发到@fastcgi中，进而调用脚本 *$PP_ROOT/web/scripts/dispatch.php* 来处理。

## 代码分析
一个典型的分发脚本代码如下：
~~~php
<?php

$library = get_cfg_var("pp.library");

require $library . "/pp/PP.php";

\pp\PP::start([ "error", "widget", "template", "plugin" ]);

?>
~~~
其中：
* `$library`为pp库的上级目录，比如：*/Users/liuxiangchao/Documents/Projects/pp/libs*，默认从*php.ini*中的`pp.library`配置选项中读取。
* `\pp\PP::start()`启动分发，并选择要开启的特性，可以根据自己的需要减少或增加。 

## 自定义配置
可以自定义`pp`路径、项目主目录、Web的路径：
~~~php
<?php

$library = "E:\\libs";

define("PP_ROOT", "E:\\projects.ppk");
define("PP_WEB", PP_ROOT . DIRECTORY_SEPARATOR . "web");

require $library . "/pp/PP.php";
...
~~~

更多自定义项目可以参考[常量](Constants)。

