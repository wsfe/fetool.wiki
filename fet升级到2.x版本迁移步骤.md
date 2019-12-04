# 升级package.json
## 安装npm-check
1. 执行`npm install -g npm-check`
2. 按空格键选择要升级的（**特别注意：只升级编译需要用到的安装包，其他的不要升级，否则可能会引起你的项目出现问题。**），选择完成之后，按**enter**键执行升级
3. 由于`mini-css-extract-plugin`的bug，所以你只能先用比较低版本的，在升级完成之后，你要指定安装`mini-css-extract-plugin`到`0.6.0`版本，否则会报错
## 升级包参考
原先配置
```
"devDependencies": {
    "babel-core": "^6.26.0",
    "babel-eslint": "^8.2.6",
    "babel-loader": "^7.1.2",
    "babel-plugin-transform-runtime": "^6.23.0",
    "babel-preset-env": "^1.6.1",
    "babel-preset-stage-2": "^6.24.1",
    "css-loader": "^0.28.7",
    "eslint": "^5.2.0",
    "extract-text-webpack-plugin": "^3.0.1",
    "file-loader": "^1.1.5",
    "mustache-loader": "^1.4.0",
    "node-sass": "^4.6.1",
    "sass-loader": "^4.1.1",
    "style-loader": "^0.19.0",
    "url-loader": "^0.5.9",
    "webpack": "^3.5.5",
    "webpack-merge": "^4.1.0"
  }
```
升级后配置
```
  "devDependencies": {
    "@babel/core": "^7.6.4",
    "@babel/plugin-transform-runtime": "^7.6.2",
    "@babel/preset-env": "^7.6.3",
    "@babel/runtime": "^7.6.3",
    "babel-eslint": "^10.0.3",
    "babel-loader": "^8.0.6",
    "css-loader": "^3.2.0",
    "eslint": "^6.5.1",
    "file-loader": "^4.2.0",
    "mini-css-extract-plugin": "^0.6.0",
    "mustache-loader": "^1.4.3",
    "node-sass": "^4.12.0",
    "sass-loader": "^8.0.0",
    "style-loader": "^1.0.0",
    "url-loader": "^2.2.0",
    "webpack": "^4.41.2",
    "webpack-merge": "^4.2.2"
  }
```
# 更改配置文件名字
将原先ft.config.js名字改成fet.config.js
# 升级配置
## 
