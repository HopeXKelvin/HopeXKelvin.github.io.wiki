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
    - 开始使用webpack
    

### node部分