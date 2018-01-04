## 常用函数
`pp`提供了一组常用函数供日常使用：
* x($name = nil, $value = nil) - 获取浏览器传递过来的参数值，并自动执行`htmlspecialchars()`函数
* xi($name, $min = null, $max = null) - 获取浏览器传递过来的参数值，并转换为整数
* xn($name = nil) - 获取浏览器传递过来的参数值，**不执行**`htmlspecialchars()`函数
* f($filename) - 取得文件对象
* o($config) - 查找配置
* p(... $args) - 打印数据的内容
* u($action, array $params = [], $hash = null) - 构造URL
* pp_autoload(... $dirs) - 添加自动加载的类库目录
* pp_cmd_args() - 取得所有命令行下传递的参数
* pp_cookie($name, $default = null) - 读取Cookie值
* pp_debug_label($label) - 记录调试标签
* pp_debug_dump() - 输出调试标签
* pp_error($code, array $params = [], $exit = true) - 显示错误信息
* pp_go($action, array $params = [], $hash = null) - 跳转URL
* pp_is_cmd() - 判断当前请求是否在命令行下
* pp_is_empty($var) - 判断变量是否为空
* pp_lang($code) - 获取语言消息
* pp_mkdir($dir, $mode = 0777, $recursive = true) - 创建目录
* pp_name_to_java($name) - 将名称转换为Java的编程风格
* pp_normalize($value, $deep = true) - 将对象转换为数组
* pp_router($route, $config = null) - 设置路由
* pp_session_start($idName = "sid") - 启动SESSION
