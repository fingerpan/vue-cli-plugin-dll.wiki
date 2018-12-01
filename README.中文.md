
# vue-cli-plugin-dll [![vue-cli3](https://img.shields.io/badge/vue--cli-3.x-brightgreen.svg)](https://github.com/vuejs/vue-cli)
Vue CLI 3 plugin for Dll and DllReference


## 起步

> 确保你安装的是 vue-cli 3.x.x 版本
```
vue -V
```

### 安装
``` bash
vue add dll 

# OR 

vue invoke dll
```


### 快速开始
> 最方便的配置

#### 你可以在`vue.config.js` 文件中的pluginOptions中定义一个dll参数对象。
```javascript
// vue.config.js

 module.exports = {
    pluginOptions: {
        dll: {
            entry: ['vue', 'vue-route']
        }
    }
 }
```

### 生成Dll文件

```bash
npm run dll

#OR

npx vue-cli-service dll
```

## 配置参数
> vue.config.js:
``` javascript
module.exports = {
  // Other options...

  pluginOptions: {
     dll: {
      // 开启 DllReferencePlugin 
      open: true,
      // 手动注入
      inject: true',
      // 入口
      entry: '',
      // 存放位置
      output: ''
    }
  }
}
```

## options

| 参数 | 类型/值集 | 描述| 默认值 | 是否必填 |
| :--- | :--- | :--- | :--- | :--- |
| entry | Object/Array/String | 入口配置 | null | true 
| open | Boolean | 启用 DllReferencePlugin  | true | false 
| output | String | chunk和manifest 存放的目录 | 'yourProjectPath/public/dll' | false 
| inject | true/false/'auto' | 自动注入 | 'auto' |  false

## 更多示例
### 入口配置
> the entry can be configured via the pluginOptions in vue.config.js
``` javascript
module.exports = {
  // Other options...

  pluginOptions: {
      dll: {
           // Single entry
          entry: ['vue', 'axios'],

          // Multiple entry
          entry: {
            vendorNameOne: ['vue-route'],
            vendorNameTwo: ['vue-vuex'], 
         }
      }
   }
}
```
