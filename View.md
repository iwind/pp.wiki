##视图
`pp`的视图采用简单的PHP文件。

##创建视图文件
要想访问视图文件，需要先创建对应的控制器，比如下面的目录结构：
~~~
mvc/
	controllers/
		index.php
		user/
			profile.php
	views/
		index/
			index.php
			search.php
		user/
			profile/
				index.php
~~~

其中 *controllers/index.php* 和 *controllers/user/profile.php* 即为控制器文件（是的！你没有看错，我们采用小写的文件名），`index`、`search`均为控制器中的动作名，然后 *views/* 目录下的 *\*.php* 文件为视图文件。

可以看到，视图文件的命名规则为：
~~~
views/控制器名/动作.php
~~~

如果控制器名是多级的，比如`user.profile`，那么目录也是对应多级的。

##显示视图内容
创建好视图文件后，需要在用户浏览时显示这些视图文件的内容，只需要在控制器中的动作中调用`display()`方法即可：
~~~php
class IndexController extends Controller {
	public function doIndex() {
		$this->display();
	}
	
	public function doSearch() {
		$this->display();
	}
}
~~~

如果想显示自己指定的别的视图文件，可以在`display()`中加入参数，比如要调用：
~~~
views/
	index/
		index.php
		index_new.php
~~~
中的 *index_new.php* ，就可以：
~~~php
class IndexController extends Controller {
	public function doIndex() {
		$this->display("index_new");
	}
}
~~~
这样就可以根据用户请求的不同，显示不同的视图内容。

##指定视图中可用变量
可以在控制器动作中指定视图中可用的变量：
~~~php
class IndexController extends Controller {
	public function doIndex() {
		$this->view->name = "Zhang San";
		$this->view->books = [ "PHP", "Java", "Python", "Erlang" ];
		$this->display();
	}
}
~~~

然后就可以直接在视图中使用了，比如：
~~~html
<ul>
{foreach $books as $book}
	<li>{$book}</li>
{/foreach}
</ul>
~~~

##视图内模版语法
###输出变量
使用`{$变量名}`的方式显示变量值：
~~~html
我的名字是{$name}
~~~

###$x.变量名
相当于[`x("变量名")`](Functions)

###$xi.变量名
相当于[`xi("变量名")`函数](Functions)

###$xn.变量名
相当于[`xn("变量名")`函数](Functions)

###{echo ...}
可以使用`{echo ...}`输出一段内容：
~~~html
{echo "Hello,World@" . date("Y-m-d") }
~~~

解析后：
~~~php
<?php echo "Hello,World@" . date("Y-m-d") ; ?>
~~~

###{php ...}
执行PHP代码：
~~~html
{php $name = "Liu Xiang" }
~~~

解析后：
~~~php
<?php $name = "Liu Xiang" ; ?>
~~~

###{url 动作名 参数数组 }
可以构造一个URL：
~~~html
<a href="{url user.index}">链接1</a>
<a href="{url user.index, [ 'id' => 10 ]}">链接2</a>
~~~

解析后：
~~~php
<a href="<?php echo u("user.index", []); ?>">链接1</a>
<a href="<?php echo u("user.index", [ 'id' => 10 ]); ?>">链接2</a>
~~~

###{view 视图片段名}
@TBD

###{source}...{/source}
保留原始内容不处理，比如：
~~~html
{source}
	这里的变量和其他语法不会起作用，比如{$name}{if}
{/source}
~~~

解析后：
~~~html
	这里的变量和其他语法不会起作用，比如{$name}{if}
~~~

###{* ... *}
注释，其中的内容在输出时不显示：
~~~html
{*
	这里的是注释
*}
~~~

解析后视图里不会显示任何内容。

目前注释里不支持其他模版语法。

###::语法
可以使用`::类名`来简洁地引用某个类，只要这个类在控制器已经引入了，比如控制器：
~~~php
<?php

...

use mvc\models\products\Product;

class IndexController extends Controller{
	
}
~~~

然后就可以在视图中使用`::Product`来引用此类：
~~~html
{if $state == ::Product::STATE_ENABLED}
	成功
{/if}
~~~

解析后：
~~~php
<?php if ($state == mvc\models\products\Product::STATE_ENABLED): ?>
成功
<?php endif; ?>
~~~


###转义
可以使用`\{`和`\}`对语法中的花括号进行转义，避免解析错误：
~~~html
{echo "标题_\{$title\}" }
~~~

解析后：
~~~php
<?php echo "标题_{$title}" ; ?>
~~~

##布局文件
@TBD

##视图解析原理
`pp`在显示视图的时候，其实是把视图文件内容先转换为`php`语法（利用`pp\tpl\Parser`类），再写入缓存文件中，默认的缓存文件目录为：
~~~
项目.ppk/
	tmp/
		tpl/	
			tpl-1181171567-index.php
			tpl-1181171569-pp.php
			tpl-1181171563-user.php
			tpl-1181171560-search.php
~~~
所以要保证 *项目.ppk/tmp/* 和 *项目.ppk/tmp/tpl/* 目录是可写的。
