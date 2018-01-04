## 常用常量
在`pp`框架中我们提供了一组常用的常量，可以在程序中使用。

| 常量        |   示例值       |   说明    | 是否可自定义 |
| :-------------: |:-------------:|:-------------:|-------------|
| DS | / | 目标分隔符 | N |
| PP_VERSION | 1.0 | 当前框架的版本号 | N |
| **PP_DOMAIN** | shop.com | 当前应用的域名 | Y |
| PP_SCHEME | http  | HTTP协议，可能为http或者https | Y |
| PP_LIBS | E:\libs | pp库所在目录 | Y |
| **PP_ROOT** | E:\projects\shop.ppk | 项目主目录完整路径 | Y |
| PP_WEB | E:\projects\shop.ppk\web | 项目主目录下的web目录所在路径 | Y |
| PP_PUBLIC | E:\projects\shop.ppk\web\public | 项目静态资源所在目录，默认为`PP_WEB . "/public"` | Y |
| PP_CODE | shopping | 项目代号 | Y |
| PP_LANG | zh_cn | 默认语言 | Y |
| **PP_ENV** | dev | 环境代号，可选值为dev、test、prod | Y |
| PP_URL_BASE | /shopping | URL前缀 | Y |
| PP_URL_DISPATCHER | index.php | 分发器脚本名，如果不为空，则在生成的URL中都需要带上这个脚本名 | Y |
| PP_DEBUG_LABEL | on | 是否打开调试标签，可选值为on或off | Y |
| PP_MODULE | user | 当前模块名，比如user.mvc下的控制器中取到的模块名都为user | N |
| **PP_CONTROLLER** | products.buy | 当前控制器完整代号 | N |
| **PP_ACTION** | index | 当前控制器中的正在执行的动作名 |  N |
| nil | nil.P2hD6eESA3gKGmR7k... | 一个固定的常量值，用于表示用户没有输入任何值 | N |

表中用**粗体**标出了最常用的一些常量。

表中可以自定义的项目，需要在[dispatch.php](Dispatcher)中在引入`PP.php`之前加入。

## nil的用法
一个函数或者方法调用时，如果用户没有任何输入，不代表此选项值为`null`，在`pp`中的`nil`更像是其他语言中的`undefined`，以下是一个`nil`应用的例子：
~~~php
/**
 * 获取或设置参数对应的值
 *
 * @param string|array $name 一个或一组参数名
 * @param mixed $value 如果不为null，则将此值赋给参数
 * @return mixed
 */
function x($name = nil, $value = nil) {
    $prefix = is_array($name) ? "" : substr($name, 0, 1);
    if ($value !== nil) {
        ...
        return $value;
    }	
}
~~~