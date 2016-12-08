##命令
`pp`中提供一组命令，方便在命令行下调用对应的处理的程序。

##创建命令
在`web/commands/`目录下，创建一个命令类，继承自`\pp\app\commands\Command`，比如命名为`UserCommand`：
~~~php
<?php

namespace commands;

class UserCommand extends \pp\app\commands\Command {

	/**
	 * 命令代号
	 *
	 * @return string
	 */
	public function code() {
		return "web.user";
	}

	/**
	 * 命令简介
	 *
	 * @return string
	 */
	public function summary() {
		
	}

	/**
	 * 命令使用帮助
	 *
	 * @return string
	 */
	public function help() {
		
	}

	/**
	 * 命令示例
	 *
	 * @return string
	 */
	public function stub() {
		
	}

	/**
	 * 执行命令
	 */
	public function run() {

		//在这里写命令程序
		
	}
}

?>
~~~

通常只需要关注`code()`和`run()`方法即可，先在`code()`中定义命令代号，可以加个前缀（比如这里的`web`），避免和框架内置的命令代号重复，然后在`run()`中写入要执行的程序代码。

###命令代号
命令代号如果由多个单词组成，可以用点（.）连接起来。

命令代号也可以是一个数组，同时在同一个命令类中定义一组命令：
~~~php
public function code() {
	return [ "web.user.upgrade", "web.user.get" ];
}
~~~

然后就可以在`run()`方法中用`subCode()`方法来区分当前调用的命令：
~~~php
/**
 * 执行命令
 */
public function run() {
	if ($this->subCode() == "web.user.upgrade") {
		...
	}
	else if ($this->subCode() == "web.user.get") {
		...
	}
}
~~~

##执行命令
在命令类中我们在`code()`方法中定义了命令代号，就可以在命令行下用以下命令执行此命令：
~~~shell
cd shop.ppk/
bin/pp web.user
~~~

如果一个命令类中定义了多个命令代号（使用上面说的数组），也是同样的调用方法：
~~~shell
cd shop.ppk/
bin/pp web.user.upgrade
bin/pp web.user.get
~~~

##循环执行
有时候我们需要制定定时任务，每隔一段时间就执行一次命令，类似于`crontab`或者Windows上的计划任务管理工具，在`pp`中提供一个`Looper`工具，可以让命令很简单的定义是否自动运行。

###配置Looper
`pp` Looper基于`crontab`，需要在`crontab`中加入以下内容：
~~~crontab
* * * * * /Users/liuxiangchao/Documents/Projects/pp/apps/360hang.ppk/bin/pp looper
~~~

##内置命令
