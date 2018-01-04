## 视图
`pp`的视图采用简单的PHP文件。

## 创建视图文件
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

## 显示视图内容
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

## 指定视图中可用变量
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

## 视图内模版语法
详细的`pp`支持的模版语法请看[模版](MVC-View-Template)一节。

## 布局文件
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

## 视图解析原理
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
