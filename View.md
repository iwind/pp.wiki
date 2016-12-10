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
可以使用`{view ...}`来引入一个视图片段，视图片段文件以`@`开头：
~~~
views/
	index/
		index.php
		@header.php
		@footer.php
~~~
其中的 *@header.php* 和 *@footer.php* 就是视图片段，然后在 *index.php* 视图中就可以这样引入：
~~~html
<html>
<body>
{view .header}

这里是内容


{view .footer}
</body>
</html>
~~~

可以看到视图片段名前面都有一个点（`.`）表示当前控制器视图下的某个视图片段，如果想引入当前模块视图下的`views/@header.php`，则可以用：
~~~html
{view @.header}
~~~
这里的规则和[控制器](MVC-Controller)构造URL的规则一致。

可以通过`{view ...}`向视图片段传递参数：
~~~html
{view .header?title=我的标题}
~~~

###{for ...}...{/for}
可以构造一个`for`循环：
~~~html
<ul>
{for $i = 0; $i < 10; $i ++}
	<li>{$i}</li>
{/for}
</ul>
~~~

解析后：
~~~php
<ul>
<?php for ($i = 0; $i < 10; $i ++): ?>
	<li><?php echo $i; ?></li>
<?php endfor; ?>
</ul>
~~~

###{foreach ...}...{/foreach}
构造一个`foreach`循环：
~~~html
<ul>
{foreach [1, 2, 3, 4] as $v}
	<li>{$v}</li>
{/foreach}
</ul>
~~~

解析后：
~~~php
<ul>
<?php foreach ([1, 2, 3, 4] as $v): ?>
	<li><?php echo $v; ?></li>
<?php endforeach; ?>
</ul>
~~~

###{if ...}...{elseif ...}...{/if}
可以在视图中做一些判断：
~~~html
{if isset($state) && $state > 0}
	<p>正常的状态</p>
{else}
	<p>不正常的状态</p>
{/if}
~~~

解析后：
~~~php
<?php if (isset($state) && $state > 0): ?>
<p>正常的状态</p>
<?php else: ?>
<p>不正常的状态</p>
<?php endif; ?>
~~~

###{var 变量名}...{/var}
可以把内容定义为变量值，然后用`{var.变量名}`来使用这个变量：
~~~html
{var myVar}
	这里是变量值的内容
{/var}

<p>
	{var.myVar}
</p>
~~~

解析后：
~~~php
?php ob_start(); ?>
	这里是变量值的内容
<?php
if (!isset($__vars)) {
	$__vars = new stdClass();
}
if (!isset($__vars->var_myVar)) {
	$__vars->var_myVar = [];
}
$__vars->var_myVar[] = ob_get_clean();
?>

<p>
	<?php
if (!empty($__vars->var_myVar)) {
	echo implode("\n", $__vars->var_myVar);
}
?>
</p>
~~~

打印结果：
~~~html
<p>
	这里是变量值的内容
</p>
~~

###{widget ...}
引入一个Widget，并循环调用Widget中的数据。

###{widget.WIDGET名称}
引入一个Widget，但不调用数据。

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
可以在 *views/* 目录下创建一个布局文件，放置一些视图公用的内容，比如菜单、网页头部和底部等：
~~~
views/
	index/
	user/
	layout.php
~~~
其中 *layout.php* 就是默认的视图文件，内容大致为：
~~~html
<html>
<head></head>
<body>
<div>这里是公用的头部</div>

<!-- 这里显示视图内容 -->
{$yield}

<div>这里是公用的底部</div>
</body>
</html>
~~~

里面用`$yield`变量定义了视图内容所在的位置。

然后就可以在控制器动作中把`display()`改成`layout()`方法即可：
~~~php
class IndexController extends Controller {
	public function doIndex() {
		$this->layout();
	}   
}
~~~

然后在动作被访问的时候，显示给用户的就是带布局文件内容的视图。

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
