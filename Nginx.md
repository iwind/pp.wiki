#Nginx
目前`pp`是和Nginx深度结合的，如果利用`pp setup`命令行创建的项目里面已经包含了相关的配置文件。

##配置应用主目录
在实际部署时，需要把所有的项目都放到同一个目录下，比如：
~~~
/opt/
   www/
       shopping.ppk/
       blog.ppk/
~~~
那么这里的*/opt/www/*就是应用的主目录，需要在Nginx中配置它，以便在项目配置文件中可以直接应用。在*nginx.conf*中的`http`中配置中，`server`配置之前加入：
~~~nginx
map $host $PP_APPS {
	default /opt/www;
}

#其他配置
server {
   ....
}
~~~


## 项目配置文件介绍
在*deploy/*目录下已经生成了一些配置文件：
~~~
nginx-node@dev.conf
nginx-node@prod.conf
nginx-node@test.conf
nginx-primary@dev.conf
nginx-primary@prod.conf
nginx-primary@test.conf
~~~

其中的`@dev`表示开发环境下的配置，`@test`表示测试环境下的配置，`@prod`表示生产环境下的配置。`-node`表示子节点的配置，通常用于负载均衡的后端服务器，默认端口为8080，`-primary`表示主节点的配置，通常用于负载均衡服务器，默认端口为80。

通常只需要打开对应环境的配置文件，修改其中的`listen`和`server_name`即可。

##引入配置文件
要引入对应的项目配置文件，首先需要决定你的前端是否已经有负载均衡服务器，如果已经负载均衡服务器，则可以直接引用子节点的配置：
~~~nginx
include /完整的路径/项目名.ppk/deploy/nginx-node@dev.conf;
~~~
其中，视环境的不同把`dev`修改为`test`或`prod`。

如果还没有负载均衡服务器，则两个文件都需要引用：
~~~nginx
include /完整的路径/项目名.ppk/deploy/nginx-primary@dev.conf;
include /完整的路径/项目名.ppk/deploy/nginx-node@dev.conf;
~~~
同样，视环境的不同要把`dev`修改为`test`或`prod`。

##让配置生效
可以在Nginx安装目录下使用
~~~shell
sbin/nginx -t
~~~
来检查配置是否有语法错误。

然后用：
~~~shell
sbin/nginx -s reload
~~~
来重新加载配置。

执行后，就可以使用域名或者IP地址来访问你的应用了。

##SSL
如果想支持`https`访问，可以参考*deploy/nginx-ssl-example.conf*的配置，修改其中的证书和密钥路径，然后把它引入到Nginx配置文件中即可。