# react+webpack+node搭建项目

## 流程

### react部分

- 安装create-react-app脚手架

```javascript
npm i --save -g create-react-app
```

- 使用脚手架生成项目
```javascript
create-react-app projectName
```

- 目录结构：
```
project-
    src-
    node_module-
    public-
    package.json
```
> 也可以考虑不用脚手架

在项目根目录创建webpack配置文件：webpack.config.js

### webpack部分

#### 安装
- 前提：安装了node以及npm工具（或者cnpm，建议使用cnpm，安装包的速度比较快）

- 安装：
    - 必备的依赖包：webpack,webpack-cli
    - 安装代码：
        ```javascript
        npm i --save-dev webpack webpack-cli
        ```
    - 利用npm脚本运行：
        - 需要在package.json文件中添加配置：
            ```javascript
            "scripts": {
                "start": "webpack --config webpack.config.js"
            }
            ```
        - 运行：
            ```javascript
            npm start
            ```
            这样就可以利用脚本命令来直接执行webpack了
    - 注意：webpack还有全局安装，但是官方更加推荐的方式还是上面的在项目中安装
- 学习
    - webpack的四大核心概念
        - Entry 入口文件

            一般用于指定入口文件，即需要进行编译和压缩的
            ```javascript
            module.exports = {
                entry: './src/index.js'
            }
            ```
        - Output 输出文件
           
            output属性用于说明webpack输出文件的目录，以及输出文件的命名规则
            
            例如：
            ```javascript
            const path = require('path');

            module.exports = {
                entry: './src/index.js',
                output: {
                    path: path.resolve(__dirname, 'dist'),
                    filename: 'index.bundle.js'
                }
            }
            ```
        - Loader 加载器

            webpack默认只能解析js脚本，而loader的作用就是可以让webpack处理各种不同类型的资源文件，并把它们转换成模块化的资源

            加载期使用module字段来表示，下面最基本的两个参数是：test，use

            test属性的值表示需要进行转换的文件（一般都是正则去匹配文件）

            use指定对文件进行转换的加载器

            例如：
            ```javascript
            module.exports = {
                module: {
                    // 规则
                    rules: [
                        {test: /\.txt$/, use: 'raw-loader'}
                    ]
                }
            }
            ```
        - Plugins 插件

            loader转换器可以满足基本类型的文件模块化，而plugins能执行更多更丰富的任务，例如：优化捆绑模块、管理资源、注入环境变量

            为了使用各种插件，使用之前需要require()进行引入，并将它添加到plugins数组中

            例如：
            ```javascript
            const HtmlWebpackPlugin = require('html-webapck-plugin');
            module.exports = {
                plugins: [
                    new HtmlWebpackPlugin({template: './src/indexhtml'})
                ]
            }
            ```
    - 开始使用webpack

        指定入口文件(entry)，输出文件(output)，资源处理规则(module)以及使用到的插件(plugins)这四个最基本最核心的内容
    

### node部分

#### express

    express作为服务层，作为本地的，启动一个web服务

    使用到比较重要的npm包：

        - express
            用于启动web服务，提供本地服务器
        - http-proxy-middleware
            用于做服务器代理，可以自由配置代理（可解决跨域请求的问题）
        - webpack,webpack-dev-middleware,webpack-hot-middleware
            服务器端直接使用webpack来运行打包配置文件