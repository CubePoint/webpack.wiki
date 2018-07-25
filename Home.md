vue-router组件分离配置模板
1. 使用import异步组件加载
   * (1) 为支持import语法，需要添加babelrc插件 syntax-dynamic-import
   * (2) 异步写法：const ComponentName = () => import(/* webpackChunkName: "ChunkName" */'@/components/ComponentName');
         在webpackChunkName中定义包名称,包名称相同打包成同一文件
2. 为保持每次打包的文件之间可独立易于替换，去除文件hash
3. vue-loaders中需要配置cssloaders extract: false，对于vue单文件组件中的style不做提取，保留在所属js中

ps:
因为去除了hash，取消了webpack缓存机制，所以浏览器中会有缓存问题出现


事项:
1. 只修改了单个页面-》替换单个页面组件
2. 增加了页面-》需要替换app.js和manifest.js    [router.js打包在app.js里面][manifest.js存放了组件包的地址]
3. 添加了新的node_modules模块-》需要替换vendor.js     [因为vendor.js里放着node_modules的模块]
4. 在异步组件中引入了新的 node_modules模块-》需要替换vendor-async.js     [因为vendor-async.js里放着异步 node_modules的模块]
