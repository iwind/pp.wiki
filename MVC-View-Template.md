## 模版
`pp`在视图中提供了一些模版语法，方便开发人员快速地调用数据。

## 输出变量
使用`{$变量名}`的方式显示变量值：
~~~html
我的名字是{$name}
~~~

## $x.变量名
相当于[`x("变量名")`](Functions)

## $xi.变量名
相当于[`xi("变量名")`](Functions)

## $xn.变量名
相当于[`xn("变量名")`](Functions)

## {echo ...}
可以使用`{echo ...}`输出一段内容：
~~~html
{echo "Hello,World@" . date("Y-m-d") }
~~~

解析后：
~~~php
<?php echo "Hello,World@" . date("Y-m-d") ; ?>
~~~

## {php ...}
执行PHP代码：
~~~html
{php $name = "Liu Xiang" }
~~~

解析后：
~~~php
<?php $name = "Liu Xiang" ; ?>
~~~

## {url 动作名 参数数组 }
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

## {view 视图片段名}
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

## {for ...}...{/for}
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

## {foreach ...}...{/foreach}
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

## {if ...}...{elseif ...}...{/if}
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

## {var 变量名}...{/var}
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
<?php ob_start(); ?>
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
~~~

### {widget ...}
引入一个Widget，并循环调用Widget中的数据。

### {widget.WIDGET名称}
引入一个Widget，但不调用数据。

### {source}...{/source}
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

## {* ... *}
注释，其中的内容在输出时不显示：
~~~html
{*
	这里的是注释
*}
~~~

解析后视图里不会显示任何内容。

目前注释里不支持其他模版语法。

## ::语法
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


## 转义
可以使用`\{`和`\}`对语法中的花括号进行转义，避免解析错误：
~~~html
{echo "标题_\{$title\}" }
~~~

解析后：
~~~php
<?php echo "标题_{$title}" ; ?>
~~~

