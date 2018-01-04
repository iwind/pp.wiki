## 项目目录
每个`pp`项目目录命名为`xxx.ppk`。

## 目录结构
一个典型的目录结构如下：

| 目录        | 说明         |
| ------------- |:-------------:|
| project.ppk/ | 项目总目录  |
|   &nbsp;&nbsp;&nbsp;&nbsp;bin/ | 命令行工具存放目录  |
|   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pp | `pp`命令行工具  |
|   &nbsp;&nbsp;&nbsp;&nbsp;data/ | 数据存放目录  |
|   &nbsp;&nbsp;&nbsp;&nbsp;deploy/ | 部署Web服务器的配置文件存放目录  |
|   &nbsp;&nbsp;&nbsp;&nbsp;docs/ | 文档存放目录  |
|   &nbsp;&nbsp;&nbsp;&nbsp;logs/ | 日志存放目录  |
|   &nbsp;&nbsp;&nbsp;&nbsp;tmp/ | 临时文件存放目录  |
|   &nbsp;&nbsp;&nbsp;&nbsp;web/ | Web应用存放目录  |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;classes/  | 类存放目录  |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;commands/  | [命令](Command)存放目录  |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;configs/  | 配置存放目录  |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;langs/  | 语言配置存放目录  |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;libs/  | 类库存放目录  |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mvc/  |  主[MVC](MVC)模块 |
|           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;configs/  |  跟当前模块相关的配置存放目录 |
|           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;controllers/  |  [控制器](MVC-Controller)存放目录 |
|           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;forms/  | 表单类存放目录  |
|           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;models/  | [模型](MVC-Model)类存放目录  |
|           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;public/  | 跟当前模块相关的资源存放目录  |
|           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;services/  | 服务类存放目录  |
|           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;views/  | [视图](MVC-View)存放目录  |
|           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;widgets/  |  Widget存放目录 |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;user.mvc/  |  另外一个模块示例 |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;public/  |  公用资源文件存放目录 |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scripts/  |  PHP脚本存放目录 |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[dispatch.php](Dispatcher)  |  请求分发脚本 |
|       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tests/  | [单元测试](Test)用例存放目录  |