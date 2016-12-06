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
~~~
map $host $PP_APPS {
	default /opt/www;
}

#其他配置
server {
   ....
}
~~~


## 项目配置文件
在*deploy/*目录下已经生成了一些配置文件：
~~~
nginx-node@dev.conf
nginx-node@prod.conf
nginx-node@test.conf
nginx-primary@dev.conf
nginx-primary@prod.conf
nginx-primary@test.conf
~~~


