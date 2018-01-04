## 版本限制
目前`pp`框架仅支持PHP7.0以上版本。

## 安装
如果你还没有安装PHP，则可以参照以下命令参数安装（Unix/Linux）：
~~~shell
./configure \
    --prefix=/opt/php \
    --enable-fpm \
    --enable-mysqlnd --with-pdo-mysql \
    --enable-zip --with-zlib \
    --enable-opcache \
    --enable-mbstring \
    --enable-pcntl \
    --with-curl
~~~

## ini配置
在*deploy/*目录下，已经预先生成好了三个环境的php.ini配置文件：
~~~
php@dev.ini
php@prod.ini
php@test.ini
~~~
可以先按照自己的需求修改里面对应的配置，然后根据环境的不同，拷贝配置到对应环境的PHP默认加载的php.ini中：
~~~ini
[pp settings]
pp.env = dev
pp.library = /opt/www/libs
pp.nginx = /opt/nginx
pp.php = /opt/php
pp.mongodb = /opt/mongodb
pp.mysql = /opt/mysql
pp.redis = /opt/redis

[pp php settings]
date.timezone = Asia/Chongqing
upload_max_filesize = 128M
post_max_size = 128M
memory_limit = 128M
max_execution_time = 30
max_input_time = 60
;pcre.jit = 1
;opcache.enable = 1

[pp php extensions]
;extension = redis.so
;extension = imagick.so
;extension = openssl.so
;extension = gd.so
;extension = bcmath.so
;extension = sockets.so
;extension = pcntl.so

[zend extensions]
;zend_extension=opcache.so
~~~

其中的相关软件的目录需要修改成实际的目录，比如Nginx、PHP、MySQL等，以便可以使用`pp`命令来操作它们，如果还没有安装这些软件，则可以暂时不用修改。
