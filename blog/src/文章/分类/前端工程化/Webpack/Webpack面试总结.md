---
icon: edit
date: 2023-10-26
category:
  - 前端工程化
tag:
  - 笔记
  - 前端考核题
  - 面试题
star: false
sticky: false
copy.disableCopy: true

---

# Webpack面试总结

1. ## webpack的作用

   1. **模块打包 ：**将不同模块的文件打包在一起，使得他们之间引用正确，执行有序。
   2. **编译兼容：** 通过 webpack 的 loader 机制，可以编译转换 .less .vue .jsx 等浏览器无法识别的格式文件；还可以将Es6等语法转为ES5等
   3. **能力扩展：** 通过 webpack 的 plugin 机制，可以进一步实现按需加载、代码压缩等功能
   4. **代码优化**：通过webpack可以对代码进行压缩合并都优化

1. ## webpack的构建流程

   1. **初始化参数**：从配置文件和 Shell 语句中读取与合并参数，得出最终的参数
   2. **开始编译**：用上一步得到的参数初始化 Compiler 对象，加载所有配置的插件，执行对象的 run 方法开始执行编译
   3. **确定入口**：根据配置中的 entry 找出所有的入口文件
   4. **编译模块**：从入口文件出发，调用所有配置的 Loader 对模块进行翻译，再找出该模块依赖的模块，再递归本步骤直到所有入口依赖的文件都经过了本步骤的处理
   5. **完成模块编译**：在经过第 4 步使用 Loader 翻译完所有模块后，得到了每个模块被翻译后的最终内容以及它们之间的依赖关系
   6. **输出资源**：根据入口和模块之间的依赖关系，组装成一个个包含多个模块的 Chunk，再把每个 Chunk 转换成一个单独的文件加入到输出列表，这步是可以修改输出内容的最后机会
   7. **输出完成**：在确定好输出内容后，根据配置确定输出的路径和文件名，把文件内容写入到文件系统 在以上过程中，Webpack 会在特定的时间点广播出特定的事件，插件在监听到事件后会执行特定的逻辑，并且插件可以调用 Webpack 提供的 API 改变 Webpack 的运行结果。

    简单说:

   1. **初始化**：启动构建，读取与合并配置参数，加载 Plugin，实例化 Compiler
   2. **编译**：从 Entry 出发，针对每个 Module 串行调用对应的 Loader 去翻译文件的内容，再找到该 Module 依赖的 Module，递归地进行编译处理
   3. **输出**：将编译后的 Module 组合成 Chunk，将 Chunk 转换成文件，输出到文件系统中

1. ## loader和plugin

   ###  **loader**

    `loader`本质就是导出为函数的Js模块，`loader runner`库会调用这个函数，然后将上一个loader产生的结果或者资源文件传进去，在该函数中对接收到的@内容进行转换，最终输出转换后的结果。因为webpack只认识js，所以通过loader对其他资源进行处理

    **Loader** **的四种类型**  我们平时使用的大部分都是普通类型的 loader，可以通过配置 enforce 属性来控制 loader 类型   Loader 按类型分可以分为四种：**前置（****pre****）、普通（normal）、行内（inline）、后置（post）**。

   ![img](https://feuux5hgzd.feishu.cn/space/api/box/stream/download/asynccode/?code=NDM3Yjc4ZDJkYmZhMDEyYmE4M2VjM2JiMTNhMzFjOTdfdGJYOG9VejF0c2tvek95aWdSNW1Rc1lGTDVvRUU4SGdfVG9rZW46UWNETGJiZzFGb1J5WUx4MTgxT2NjcmcwbnBmXzE2OTk1MzcxMDU6MTY5OTU0MDcwNV9WNA)

   - **Pitching** **Loader** ： Loader 上的 pitch 方法，按照 后置(post)、行内(inline)、普通(normal)、前置(pre) 的顺序调用。 **module.exports.pitch = pitchLoader**
   - **NormalLoader**： Loader 上的 常规方法，按照 前置(pre)、普通(normal)、行内(inline)、后置(post) 的顺序调用。模块源码的转换， 发生在这个阶段。**（module.exports = function(){}）**
   - **熔断机制：**即当 `pitch loader` 中有返回值 即 return value 时，此时就会执行**上一个 Loader 对象**的`normal loader`

    **常用的** **Loader**

   - babel-loader ： 基于 babel 用于解析 JavaScript 文件 
   - style-loader：将CSS插入到HTML页面中的`<style>`标签的loader。
   - ts-loader: 打包编译 Typescript
   - url-loader: 用于处理图片，若图片大于指定大小，将图片打包资源否则转换为 base64 字符串合并进 js 
   - less-loader 
   - postcss-loader: 补充 css 样式在各个浏览器内核前缀 
   - eslint-loader: 检查代码是否规范，是否存在语法错误

    **loader****的执行顺序为：从下到上，从右到左。**

   ###  **Plugin**

    **关于 Tapable**  `Tapable`是一个类似于 Node.js 中的 [EventEmitter](https://link.juejin.cn/?target=https%3A%2F%2Fwww.npmjs.com%2Fpackage%2Fevents) 的库，但它**更专注于自定义事件的触发和处理**。通过 [tapable](https://link.juejin.cn/?target=https%3A%2F%2Fwww.npmjs.com%2Fpackage%2Ftapable) 我们可以注册自定义事件，然后在适当的时机去触发执行。 webpack 实际上是一种基于**事件流**的机制，他的工作流程就是将各个插件串联起来，实现这一切的核心就是 Tapable，webpack 内部通过 tapbale 会提前定义好一系列不同阶段的 hook，然后定时的去执行（执行 call 函数），插件要做的就是通过`tap`进行事件的注册  **plugin** plugin 实际上就是一个普通的函数，在挂载到 webpack 上时 ，会调用 **apply** 方法 （内部规定），我们可以在 apply 函数中监听各种生命周期钩子 ，到达指定的时间点就会执行 

   1. 在webpack函数的`createCompiler`方法中，注册了所有的插件； 
   2. 在注册插件时，会调用插件函数或者插件对象的apply方法； 
   3. 插件方法会接收`compiler`对象，我们可以通过`compiler`对象来注册Hook的事件； 
   4. 某些插件也会传入一个`compilation`的对象，我们也可以监听`compilation`的Hook事件；

    **常用的 plugin**

   1. SplitChunksPlugin：手动分割代码
   2. MiniCssExtractPlugin：提取CSS代码
   3. terser-webpack-plugin: 压缩js代码，支持压缩 ES6 
   4. speed-measure-webpack-plugin: 可以看到每个 Loader 和 Plugin 执行耗时 （整个打包耗时、每个 Plugin 和 Loader 耗时）
   5. size-plugin：监控资源体积变化，尽早发现问题
   6. css-minimizer-webpack-plugin：压缩CSS
   7. HtmlWebpackPlugin：用来生成html模板和html文件压缩

1. ## loader和plugin区别

**Loader** 本质上是一个函数，在该函数中对接收到的内容进行转换，返回转换后的结果，即对其他类型的资源进行预处理。 **Loader：** 在 `module.rules` 中进行配置，作为类型的解析规则，类型为数组。每一项都是 `Object`，包括了 `test`（类型文件） 、`loader`、`options` 等属性 **Plugin** 就是插件，本质是一个类，基于事件流框架`Tapable`，可以拓展 webpack 功能。在 webpack 运行周期内会广播许多事件，Plugin 可以监听这些事件，在合适的时机通过 webpack 提供的 api 修改输出结果 **plugin** 在 `plugins` 中单独配置，类型为数组，每一项都是一个 `plugin` 的实例，参数通过构造函数传入

1. ## Tree shaking原理

**什么是TreeShaking** TreeShaking是一种基于ESModule规范的技术，他会在运行过程中静态分析模块之间的导入导出，确定ESModule模块中哪些导出值未曾被其他模块使用，并将其进行删除，以此来实现打包产物的优化 。 **如何启动TreeShaking** 

- 使用ESModule规范编写模块代码 
- 配置`optimization.usedExports` 为`true`，启动标记功能
- 启动代码优化功能，可以通过如下方式实现：
  - 配置 `mode = production`
  - 配置 `optimization.minimize = true`
  - 提供 `optimization.minimizer` 数组

**sideEffects作用**  一般用于开发模块时标记模块代码是否有副作用。 在TreeShaking过程中会先检查这个模块所属的 `package.json` 中的 `sideEffects` 标识，以此来判断这个模块是否有副作用，如果没有副作用的话，这些没用到的模块就不会被打包 **TreeShaking为什么使用ESModule规范 ？**  TreeShaking中最主要的一个步骤是对模块进行静态分析，找出导出但未被使用的变量或者模块并打上标记后清除。静态分析这一步骤则是基于**ESModule规范**进行实现的。 

上述代码即只有运行环境是开发环境下时才进行导入导出操作。 **实现原理** tree-shaking的过程类似于js的垃圾回收机制，即 分析-> 标记 -> 清除  大致可以分为三个步骤：

1. 构建阶段，收集模块导出的变量并记录到模块依赖关系图 `ModuleGraph`变量中 
2. 解析过程，遍历`ModuleGraph`变量，标记模块导出但未被使用的变量
3. 生成阶段，如果变量未被使用则删除对应的导出语句

**收集模块导出** 

1. 将模块的所有ESM导出语句转换为Dependency对象，并记录到module的dependencies集合中
   1. 具名导出转换为 HarmonyExportSpecifierDependency 对象
   2. 默认导出转换为HarmonyExportExpressionDependency 对象
2. 当所有模块编译完成后，触发 compilation.hooks.finishModules 钩子 ，执行回调：
   1. 从入口文件开始读取 ModuleGraph存储的模块信息，遍历所有module对象中的dependcies数组,将所有的依赖对象转化为exportInfo对象后存入ModuleGraph体系中

**标记模块导出**

1. 从entry文件开始遍历ModuleGraph存储的 module对象 ， 遍历每一个module对象所对应的exportInfo数组
2. 遍历每一个exportInfo对象，判断该对象所对应的dependency是否被其他模块调用
3. 任意被调用的模块都标记为已使用 ， 并记录被如何使用 

**打包生成代码**

1. 打包阶段调用插件生成代码
2. 读取ModuleGraph存储的 exportsInfo 信息，判断哪些导出值被使用，哪些未被使用
3. 将已经被使用的和未被使用的导出值进行存储后，遍历存储结果生成最终代码

**删除Dead Code**  经过上述操作后，模块导出列表中未被使用的导出值都不会定义在 _webpack_exports_ 对象中，并生成一段不可执行的 Dead Code， 之后由 Terser等工具删除掉这些无用代码，形成完整的 **TreeShaking** 操作

1. ## 热更新(HMR)原理

webpack 的热更新又称为热替换（`Hot Module Replacement`），缩写为 `HMR`，这个机制可以做到不用刷新浏览器而将新变更的模块替换掉旧的模块。

HMR 的核心就是客户端从服务端拉取更新后的文件，准确的说是 chunk diff（chunk需要更新的部分），实际上 webpack-dev-server 与浏览器之间维护了一个 `WebSocket`，首次启动时会将编译后的文件以及唯一的 hash 传给客户端，客户端拿到后进行渲染，当本地资源发生变化时，webpack-dev-server会向浏览器推送更新，并带上构建时的 hash，让客户端与上一次资源进行对比。客户端对比出差异后会向 webpack-dev-server 发起 `ajax` 请求来获取更改内容（文件列表、hash），这样客户端就可以再借助这些信息继续向 webpack-dev-server 发起 `jsonp` 请求获取该 chunk 的增量更新。后续的部分由 `HotModulePlugin` 来完成，提供了相关的 API 以供开发真针对自身场景进行处理，像 `react-hot-loader` 和 `vue-loader` 都是借助这些 API 实现 HMR。

**首次启动**

1. 会将编译后的文件以及唯一的 hash 传给客户端，客户端拿到后进行渲染 ，并保存
   1.  `lastHash=currentHash=h1`
   2. 当我们启动热更新后，webpack-dev-server 会先往客户端代码中写入两个文件用于：
      1. websocket 相关代码，用于和服务端通信
      2. 客户端接收到最新代码后更新代码
   3. 启动两个服务：
      1. 本地 http 服务，这个服务会为我们提供编译后的结果，浏览器可以通过该服务获取到编译后的内容
      2. websocket 服务： 监听当本地代码发生变化时，通知客户端获取新的代码，用于热更新 

如何监听到本地文件发生变化？  

> 编译时 webpack 会开启 watch模式 ，每次编译后的文件会生成一个唯一 hash。 watch 模式：使用监控模式开始启动 webpack 编译，在 webpack 的 watch 模式下，文件系统中某一个文件发生修改，webpack 监听到文件变化，根据配置文件对模块重新编译打包，每次编译都会产生一个唯一的 hash 值

**二次编译**

1. 当本地文件发生变化时，重新编译生成一个 hash 值即 hash = h2  ，并将 hash = h2 发送给客户端，客户端修改自身变量` lastHash = h1 currentHash = h2 `
   1. 使用 hash = h1 向服务端发送请求获取 json 数据 ，目的是获取变更的代码块：  服务端接收到请求后，使用 hash = h1 与 自身最新的 hash=h2 进行比较，找出变更的代码块后返回给客户端
   2. 客户端获取到变更的代码块后，使用 hash=h1 向服务端获取**变更的模块：** 服务端接收到请求后，使用 hash = h1 与 自身最新的 hash=h2 进行比较，找出变更的模块后返回给客户端
   3. 客户端拿到变更的模块后，重新执行依赖该模块的模块，达到更新的目的 

**注意：** lastHash 和 currentHash 的作用： 

- 服务端并不知道当前客户端的 hash 是多少，如果发生多窗口（即又连接一个客户端）就会发生错误 

**总结：** 当我们使用`webpack-dev-server`启动开发服务器后，他会在后台启动一个 websocket 服务，并在浏览器中注入两个文件用于保持 websocket 的通信 。  **构建阶段：**webpack 会监听文件变化，当一个文件发生变化时，webpack 会重新构建出一个完整的模块依赖图，并根据依赖图来进行转换，并生成一个新的模块以及唯一的一个 hash，同时会与旧的模块进行对比找出哪些部分发生变化。  **更新阶段：**当生成一个新的 hash 后，websocket 会将新的 hash 值发送给客户端，客户端将 lastHash 发送给服务端，并请求变更的补丁文件 ，服务端会检查新旧模块之间的差异，并生成一个补丁文件（新旧模块的差异），并将补丁文件发送给客户端。客户端接收到补丁文件后，会使用 webpack 提供的模块热替换 API 将补丁文件应用到页面中，实现了热更新。（热更新时只有更改的模块及其依赖项会被重新编译和热更新，而不是整个应用程序。

1. ## sorce-map

在开发过程中，我们经常需要对编译后的代码进行调试，但是编译后的代码往往很难阅读和理解。`Source Map`（源映射）是一种文件格式，它可以将编译后的代码映射回源代码。通过使用Source Map，我们可以在浏览器中直接调试源代码，而不需要在编译后的代码中进行调试。

**怎么配置****Source** **Map**：在Webpack中，可以使用devtool配置选项来生成Source Map。常用的选项有：

1. eval：生成每个模块的eval代码，并且模块执行完后，eval代码被执行。这种方式速度很快，但是不适合生产环境。
2. source-map：生成独立的source-map文件，适合生产环境，但是会增加构建时间和文件大小。
3. cheap-source-map：生成source-map，但是不包含列信息，适合大型项目。
4. cheap-module-source-map：生成source-map，同时会将loader的sourcemap也加入进来。

1. ## babel和polyfill

Babe是一个广泛使用的 JavaScript 编译器，主要用于旧浏览器或者环境中将ECMAScript 2015+代码转换为向后兼容版本的JavaScript和将ts，React代码转为Js等等； 

包括：语法转换、源代码转换、Polyfill实现目标环境缺少的功能等； **Babel原理** babel的转移过程分为三个阶段，这三个步骤分别是：

1. 解析（parsing）：将代码解析生成抽象语法树（AST），先**词法分析**再**语法分析**的过程，最终转为AST。 使用`@babel/parser`解析代码，对不同词法添加不同`type`。
2. 转换（Transform）：对于AST进行变换的一系列的操作，babel接收得到的AST并通过babel(遍历)的相关插件`babel-traverse`对其进行遍历，在此过程中进行添加，更新以及移除等操作。
3. 生成（Generate）：将变换后的AST再转换为JS代码，转换成字符串形式的代码，同时还会创建源码映射`（source map）`，使用到的模块是`babel-generator`。

**什么是Polyfill** babel 对一些新的 API 是无法转换，比如 Generator、Set、Proxy、Promise 等全局对象，以及新增的一些方法：includes、Array.form 等。所以这个时候就需要一些工具来为浏览器做这个兼容。 官网的定义：`babel-polyfill` 是为了模拟一个完整的 ES6+ 环境，旨在用于应用程序而不是库/工具。 比如，现代浏览器应该支持 fetch 函数，对于不支持的浏览器，网页中引入对应 fetch 的 polyfill 后，这个 polyfill 就给全局的`window`对象上增加一个fetch函数，让这个网页中的 JavaScript 可以直接使用 fetch 函数了，就好像浏览器本来就支持 fetch 一样。

![img](https://feuux5hgzd.feishu.cn/space/api/box/stream/download/asynccode/?code=ZDBmZTAzNzZiNjkwMWU2OWU4YjQzNDNjYTgzOTI5ZDNfSzVLZ2dhY2xYZGgxR1BwV0x5eXV3dkU0REo1NDhGenRfVG9rZW46WGVIUGJFb3ltb1dXb0d4QmxOeWNrV2I1bmJmXzE2OTk1MzcxMDU6MTY5OTU0MDcwNV9WNA)

1. 使用 `babel-polyfill` 会导致打出来的包非常大，很多其实没有用到，对资源来说是一种浪费。
2. `babel-polyfill` 可能会污染全局变量，给很多类的原型链上都作了修改，这就有不可控的因素存在。

因为上面两个问题，所以在 Babel7 中增加了 `babel-preset-env`，我们设置 `useBuiltIns`这个配置项就可以实现按需加载 `babel-polyfill` 啦。

- false: 不使用polyfill进行填充
- usage: 会根据代码中出现的语言特性自动检测需要的polyfill，这样可以使得ployfill数量最小化，打包的包会相对小一些
- entry:如果项目依赖的某一个库本身使用了某些polyfill的属性，但是因为用的是usage可能会报错。所以，如果你担心出现这种情况，可以使用 entry并且需要在入口文件中添加 ``import 'core-js/stable'; import 'regenerator-runtime/runtime'`;这样做会根据 browserslist 目标导入所有的polyfill，但是对应的包也会变大；

1. ## 自定义loader和自定义plugin

**自定义****Loader**

可以使用`loader-utils`这个库，调用相关API `getOptions()` 获取参数等等 

使用`schema-utils`这个库，对参数进行检验

基本思路：因为 loader 支持链式调用，所以开发上需要严格遵循“单一职责”，每个 loader 只负责自己需要负责的事情。loader 拿到的是源文件的内容（`content`），通过`this.getOptions()`拿到传入的参数，可以通过返回值的方式将处理后的内容输出或者通过 `this.callback()` `同步方式`将内容返回出去，也可以调用 `this.async()` 生成一个`异步的函数`， `callback` 来处理传入的内容，再通过调用 `cabllback（）`将处理后的内容返回出去。开发的过程中尽量使用`异步 loader`。使用 `schema-utils` 来检验的我们的参数。然后再利用第三方提供的模块进行 loader 的开发。

**自定义Plugin**

自定义plugin本质是一个类，这个类实现了`apply`方法，在`apply`方法中，通过`compiler`对象注册一个或多个Webpack生命周期事件的监听器，然后在监听器函数中，实现自定义的逻辑。

webpack 的 `Tapable` 事件流机制保证了插件的有序性，使得整个系统扩展性良好。 通过 `consturctor` 获取传入的配置参数，`apply()` 方法得到 `compiler`，compiler 暴露了和 webpack 整个生命周期相关的钩子，通过 `compiler.hooks.thiscompilation` 初始 `compilation`。`compilation` 暴露了与模块和依赖有关的粒度更小的事件钩子，再使用相关的 hooks 对资源进行添加或者修改。`emit` 事件发生时，可以读取到最终输出的资源、代码块、模块及其依赖，并进行修改（emit 事件是修改 webpack 输出资源的最后时机）。 异步的事件需要在插件处理完任务时调用回调函数通知 webpack 进入下一个流程，不然会卡住。

1. ## webpack性能优化

1. 代码分割
   1.  使用多入口文件对代码进行手动分离，直接在`entry`中指定多个入口即可，使用入口依赖对多个入口文件都依赖的库进行共享去重操作
   2.  使用`SplitChunksPlugin`手动分割
   3. ![img](https://feuux5hgzd.feishu.cn/space/api/box/stream/download/asynccode/?code=NGYxNDNjMWVlYTQxOTRkNzE5M2ZmNzYwYjA0MWQxNWFfbVF6YWtBVFJ4UU8zNDczaVFFZUJpZlk2bVFjalJnZ3RfVG9rZW46RlVlSmJyR0k0b1BHbXN4eTdlb2M5N0N5blJkXzE2OTk1MzcxMDU6MTY5OTU0MDcwNV9WNA)

使用`import()`动态加载模块

1. CDN
   1.  CDN(内容分发网络)是指通过相互连接的网络系统，利用最靠近每个用户的服务器；更快、更可靠地将音乐、图片、视频、应用程序及其他文件发送给用户；来提供高性能、可扩展性及低成本的网络内容传递给用户
   2.  将第三方资源和静态资源放到CDN服务器上
   3.  直接配置CDN服务器：`output` 的`publicPath` 属性配置为服务器地址
   4.  使用第三方库的CDN服务器：通过 `externals` 配置，来排除一些库的打包；然后将第三方库的cdn地址写到script标签上
2. 提取CSS
   1.  MiniCssExtractPlugin可以帮助我们把css提取到一个单独的文件里
3. HTML JS CSS文件压缩
   1. **要进行手动文件压缩配置，我们需要打开minimize，然后配置minimizer属性**
   2. `HtmlWebpackPlugin`插件用来生成HTML的模板，事实上它还有一些其他的配置：
      - inject：设置打包的资源插入的位置
        - true、 false 、body、head
      - cache：设置为true，只有当文件改变时，才会生成新的文件（默认值也是true）
      - minify：默认会使用一个插件html-minifier-terser
   3. 使用`Terser`对Js代码进行压缩
      - Terser是一个JavaScript的解释（Parser）、Mangler（绞肉机）/Compressor（压缩机）的工具集；
      - Terser可以帮助我们压缩、丑化我们的代码，让我们的bundle变得更小。
      - **真实开发中，我们不需要手动的通过terser来处理我们的代码，我们可以直接通过webpack来处理：**
        - 在webpack中有一个minimizer属性，在**production**模式下，默认就是使用**TerserPlugin**来处理我们的代码的；
        - 如果我们对默认的配置不满意，也可以自己来创建**TerserPlugin**的实例，并且覆盖相关的配置；
      - **首先，我们需要打开minimize，让其对我们的代码进行压缩（默认production模式下已经打开了）**
      - 其次，**我们可以在minimizer创建一个TerserPlugin：**
        - extractComments：默认值为true，表示会将注释抽取到一个单独的文件中；
          - 在开发中，我们不希望保留这个注释时，可以设置为false；
        - parallel：使用多进程并发运行提高构建的速度，默认值是true
          - 并发运行的默认数量： os.cpus().length - 1；
          - 我们也可以设置自己的个数，但是使用默认值即可；
        - terserOptions：设置我们的terser相关的配置
          - compress：设置压缩相关的选项；
          - mangle：设置丑化相关的选项，可以直接设置为true；
          - toplevel：顶层变量是否进行转换；
          - keep_classnames：保留类的名称；
          - keep_fnames：保留函数的名称；
   4. `css-minimizer-webpack-plugin`是使用cssnano工具来优化、压缩CSS
4. HTTP压缩
   1. HTTP压缩是一种内置在 服务器 和 客户端 之间的，以改进传输速度和带宽利用率的方式；
   2. HTTP压缩的流程什么呢？
      - HTTP数据在服务器发送前就已经被压缩了；（可以在webpack中完成）
      - 兼容的浏览器在向服务器发送请求时，会告知服务器自己支持哪些压缩格式；
      - 服务器在浏览器支持的压缩格式下，直接返回对应的压缩后的文件，并且在响应头中告知浏览器；
   3. 常见的压缩格式：**gzip** br
   4.  webpack中相当于是实现了HTTP压缩的第一步操作，我们可以使用`CompressionPlugin`。
5. Tree Shaking
   1. **在****optimization****中配置usedExports为true，来帮助Terser进行优化；**
   2. **在package.json中配置sideEffects，直接对模块进行优化；**

CSS的Tree Shaking需要借助于一些其他的插件—— `PurgeCSS`

- paths：表示要检测哪些目录下的内容需要被分析，这里我们可以使用glob；
- 默认情况下，Purgecss会将我们的html标签的样式移除掉，如果我们希望保留，可以添加一个safelist的属性；

1. 作用域提升Scope Hoisting
   1.  将函数的作用域进行提升，将不同模块中的函数合并到一个模块中执行，使得webpack打包后的代码更小、运行更快。
   2.  production模式下默认开启
   3.  development模式下通过`new webpack.optimize.ModuleConcatenationPlugin()`开启

1. ##  webpack生命周期

1. `beforeRun`在 Webpack 开始读取配置之前，该钩子将被调用。
2. `run`在 Webpack 开始编译时，该钩子将被调用。
3. `watchRun`在使用 `webpack-dev-server` 进行开发时，该钩子将被调用。
4. `beforeCompile`在 Webpack 开始编译之前，该钩子将被调用。
5. `compile`在 Webpack 开始编译时，该钩子将被调用。
6. `thisCompilation`在创建新的 Compilation 对象时，该钩子将被调用。
7. `compilation`在编译时，每当 Webpack 生成一个新的 Compilation 对象时，该钩子将被调用。
8. `emit`在生成资源之前，该钩子将被调用。
9. `afterEmit`在生成资源之后，该钩子将被调用。
10. `done`在 Webpack 编译完成时，该钩子将被调用。
11. `assetEmitted` 生命周期钩子是在所有资源（如 JavaScript、CSS、图片等）都已经生成到输出目录中后，即 webpack 打包完毕后触发的。
