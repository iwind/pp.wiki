## MVC
`pp`中支持完整的MVC结构：
* [`Model`](MVC-Model) - `pp`提供了完整的数据库查询和操作
* [`View`](MVC-View) - `pp`提供了简单的视图模版
* [`Controller`](MVC-Controller) - `pp`提供了简单的控制器

每个MVC下都支持以下几个目录：
~~~
mvc/
  classes/ - 通用类文件
  configs/ - 配置
  controllers/ - 控制器
  public/ - 静态资源文件
  views/ - 视图文件
~~~

## 多个MVC模块
`pp`支持多个MVC模块：
~~~
web/
   mvc/
   portal.mvc/
   shop.mvc/
   user.mvc/
~~~

只需要创建对应的目录即可，不需要额外的配置。

### 访问MVC模块
如果要访问控制器中的动作，请参考[控制器](MVC-Controller)；如果是`public/`下的静态资源，比如 *user.mvc/public/js/tree.js*，只需要通过：
~~~
http://my-domain/@user/js/tree.js
~~~
访问即可，注意模块名加`@`，并去掉路径中的`public`。

如果静态资源在正常的`mvc`下，没有模块名，则可以通过：
~~~
http://my-domain/js/tree.js
~~~
访问，不需要加`@`。

### 命名空间
`mvc`下的类命名空间为：
~~~
mvc\classes
mvc\controllers
...
~~~

其他MVC模块，如`user.mvc`下的类命名空间为：
~~~
user\mvc\classes
user\mvc\controllers
...
~~~

### 把MVC模块放在项目外
可以把MVC模块放到项目目录之外，有以下的好处：
* 如果不同模块之间的关联很小，可以放在不同的目录之外方便维护，也可以有单独的源码控制仓库（Git或SVN）
* 不同的模块的开发人员不同，放在不同的目录下，可以减少冲突的可能性
* 每个模块可以单独发布，不用担心会影像主项目

`pp`中有固定的目录结构，要把MVC模块放在项目代号对应的目录中：
~~~
apps/
	shop.ppk/  #主项目
		web/
			mvc/
			admin.mvc/
	shop.mvcs/  #扩展的MVC模块所在目录
		portal.mvc/
			controllers/
			views/
		buy.mvc/	       		
~~~

其中`shop.mvcs`就可以放一些需要独立维护的模块，除了`public/`目录下的资源要使用新的Nginx配置才能访问外，控制器的访问方式和正常项目目录下的MVC模块一致。
