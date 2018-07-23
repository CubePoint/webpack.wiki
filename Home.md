vue-router组件分离配置模板
1. 使用import异步组件加载
   * (1) 为支持import语法，需要添加babelrc插件 syntax-dynamic-import
   * (2) 异步写法：const ComponentName = () => import(/* webpackChunkName: "ChunkName" */'@/components/ComponentName');
         在webpackChunkName中定义包名称,包名称相同打包成同一文件
2. 为保持每次打包的文件之间可独立易于替换，去除文件hash
3. vue-loaders中需要配置cssloaders extract: false，对于vue单文件组件中的style不做提取，保留在所属js中

ps:
因为去除了hash，取消了webpack缓存机制，所以浏览器中会有缓存问题出现