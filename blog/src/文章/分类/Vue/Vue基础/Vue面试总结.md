---
icon: edit
date: 2023-11-09
category:
  - vue
tag:
  - 笔记
  - 前端考核题
  - 面试题
star: false
sticky: false
copy.disableCopy: true
---

# Vue面试前总结

## 对Vue的理解

前端的一个js框架，用于构建用户界面

**1**.**响应式数据绑定：** Vue 提供了响应式的数据绑定机制，通过使用 Vue 实例中的数据作为模型，可以将数据与 DOM 元素进行绑定。当数据发生变化时，DOM 自动更新以反映最新的数据状态，无需手动操作 DOM。这大大简化了数据管理和视图更新的过程。

**2. 组件化开发：** Vue 支持组件化开发，将用户界面拆分成独立、可复用的组件。每个组件都有自己的状态和行为，可以通过组合和嵌套来构建复杂的页面结构。组件的封装性和复用性使得代码更加模块化，易于维护和扩展。

**3. 虚拟** **DOM****：** Vue 使用虚拟 DOM 技术来高效地更新视图。当数据发生变化时，Vue 会先生成一个虚拟 DOM 树，然后通过比较新旧虚拟 DOM 树的差异，只更新发生变化的部分，最后将变化的部分应用到实际的 DOM 上。这种优化策略减少了对实际 DOM 的直接操作，提高了性能和渲染效率。

**4. 生命周期钩子：** Vue 提供了一系列的生命周期钩子函数，允许开发者在组件不同阶段执行自定义的逻辑。通过这些钩子函数，可以控制组件的初始化、挂载、更新和销毁等过程，实现更精细的控制和功能扩展。

**5. 插件生态系统：** Vue 拥有丰富的插件生态系统，开发者可以通过引入第三方插件来扩展 Vue 的功能。这些插件可以用于添加路由功能、状态管理、表单验证、数据请求等，提供了更多的工具和功能选项，满足不同项目的需求。

综上所述，Vue 是一个灵活、高效的前端框架，通过其响应式数据绑定、组件化开发、虚拟 DOM 和生命周期钩子等特性，使得构建现代化的、交互式的前端应用变得更加便捷和可维护。

## Vue2和Vue3的区别：

1. **监测****机制**：3.0基于Proxy的observe来实现的，消除了Object.defineProperty存在的问题
2. **对象式的组件声明方式**：Vue2.0中的组件是通过声明的方式来传入一系列option，Vue3.0修改了组件的声明方式，改写成了类式的写法
3. **体积更小**：通过webpack的tree-shaking功能(静态的分析模块之间的导入与导出，确定ESModule模块中哪些导出值未被使用，并将其进行删除)
4. **Composition API**：Vue 3 引入了 Composition API，这是一种新的组件组织形式。与 Vue 2 的 Options API 相比，Composition API 提供了更灵活和可组合的函数式编程方式，使得组件逻辑更易于阅读、测试和重用。
5. Vue3支持**Fragments**，组件可以拥有多个根节点

## vue和react的异同：

​      相同点：

​           1.**组件化开发**：两者都支持组件化开发，将页面分解成独立的组件，使开发更模块化，维护性更高

​           2.**虚拟DOM**：Vue和React都是虚拟DOM来管理DOM更新，通过在虚拟DOM上进行操作，减少直接对实际DOM的操作提高性能

​           3.**响应式更新**：Vue和React都提供了响应式的数据绑定，当数据发生变化时，自动更新视图

​           4.**都有props的概念**，允许组件间的数据传递

​    不同点：

​           1.**数据流**：Vue支持双向数据流，

​                         React一直提倡单向数据流

​           2.**虚拟DOM**：Vue可以更快速的计算虚拟DOM的差异，这是由于他在渲染过程中，会跟踪每一个组件的依赖关系，不需要重新渲染整个组件树，

​                            React每当应用的状态发生变化时，全部子组件都会重新渲染

​           3.**组件化**：模板的编写是不同的，

​                          Vue是基于模板语法的编写，将HTML和JS结合在一起，使用指令处理DOM操作，

​                           React使用JSX语法，将两者结合，使用组件和函数来描述页面

​          4.**监听数据的实现原理不同**：vue通过getter/setter以及一些函数的劫持能精确知道数据变化，不需要特别的优化就可以达到很好的性能

​                                     React默认是通过比较引用的方式进行的，可能导致不必要的虚拟DOM渲染，需要进行(pureComponent/shouldComponentUpdata)进行优化，这是因为Vue使用的是可变数据，而React更强调数据的不变性

​          5.**高阶组件**：react通过高阶组件(HOC)进行扩展

​                             而Vue需要通过mixins来扩展(HOC接受一个组件作为参数返回一个新的组件)

​          6**.构建工具**：React=>Create React APP

​                            Vue=>vue-cli

## Vue的响应式基本原理：

Vue的响应式原理是通过数据劫持和依赖追踪来实现的

当创建一个Vue实例时，Vue会遍历data中的属性，使用Object.defineProperty()将他们转换为getter/setter,在内部追踪相关依赖，在属性被访问或修改时通知他们。每个组件实例都有相应的watcher程序实例，他会在属性被渲染的过程中把属性记录为依赖，当依赖项的setter被调用时，会通知watcher重新计算，从而使他关联的组件得以更新

> 1. **数据劫持**（Data Observation）：Vue使用了一个名为"响应式系统"的机制来实现数据劫持。它通过使用`Object.defineProperty()`方法来劫持（拦截）对象的属性访问器（getter和setter），从而能够在属性被读取或修改时执行特定的操作。当访问被劫持的属性时，Vue会收集依赖并建立起与Watcher之间的关联。
> 2. **依赖追踪**（Dependency Tracking）：在Vue的响应式系统中，每个被劫持的属性都有一个对应的Dep对象与之关联。Dep对象维护着一个Watcher对象的列表，用于存储依赖该属性的所有Watcher。当属性被读取时，Watcher对象会被添加到Dep的订阅者列表中。
> 3. **Watcher对象**：Watcher是Vue中的一个观察者对象，用于收集依赖和触发更新。在模板解析过程中，Vue会为模板中的每个表达式创建一个对应的Watcher对象。Watcher对象会在表达式中读取响应式属性时，将自身添加到相关属性的Dep订阅者列表中。
> 4. **模板解析**（Template Parsing）：Vue使用模板语法来描述视图和数据之间的绑定关系。在模板解析阶段，Vue会分析模板中的表达式，并为每个表达式创建对应的Watcher对象。这些Watcher对象会在表达式中读取响应式属性时建立起依赖关系。
> 5. **数据更新**：当响应式属性发生变化时，其setter方法会被调用。在setter方法中，Vue会通知与该属性相关的所有Watcher对象进行更新操作。更新操作会触发重新计算模板中的表达式，并将更新后的结果应用到相应的DOM元素上，从而实现视图的更新。

## 双向数据绑定的原理：(数据Model与视图View之间的相互关联)

​    1.**监听数据变化**：使用Object.defineProperty()或Proxy等方式对数据进行监听，给他们绑定getter和setter方法

​    2.**模板编译**：将模板编译成虚拟DOM，并将数据绑定在相应位置

​    3.**视图监听**：监听用户的输入事件，捕获用户对视图的修改操作

​    4.**数据更新**：当用户对视图进行修改时，会触发相应的事件处理函数，更新模型中的数据

​    5.**视图更新**：数据发生变化时，触发相应的事件处理函数，对试图进行修改

### 使用defineProperty()进行数据劫持的缺点：

​    缺点：

​         1.**不能监听数组的变化**：只能监听对象的变化，不能监听数组的变化

​          2.**不能进行深度监听**：只能监听对象的一层属性，如果需要对整个对象进行深度监听，需要递归遍历对象的所有属性

​          3.**新增或删除属性无法监听**：Object.defineProperty() 只能监听已经存在的属性，无法监听新增或删除的属性。当对象的属性发生变化时，需要手动调用 Vue.js 的 $set 或 $delete 方法才能触发响应函数

​          4.对象属性较多时，**初始化耗时较**，Object.defineProperty() 需要对每个属性都进行劫持，当对象属性较多时，初始化耗时较长，可能会影响用户的体验

​    我们ES6新增了proxy实现数据劫持，它可以完美的监听到任何方式数据的变化，缺点：兼容性问题

因此Vue3就提供了**Proxy**:对原始对象进行拦截、过滤、修改或增强，从而实现对对象的动态代理

​     Proxy的基本用法：

```JavaScript
 const proxy = new Proxy(target,handler)
 target：要代理的目标对象。
 handler：一个对象，包含一个或多个代理方法的配置
```

## proxy的优点

- proxy可以代理整个对象而非对象属性，这样只需做一层代理就可以监听同级结构下的所有属性
- proxy可以监听数组的变化
- 不需要使用Vue.$set或Vue.$delete触发响应式
- 支持Map，Set，WeakMap，WeakSet

## MVVM,MVC,MVP:

   是三种软件架构设计模式，通过分离关注点的方式组织代码结构，提高效率

Model：数据和业务逻辑,View：视图页面的显示,VM：ViewModel：监听Model中数据的改变并且控制视图的更新

##### **MVC**：

当Model层发生变化时他会通知有关View层更新页面Controller层是View层和Model层的纽带，当用户与页面进行产生交互时，Controller中的事件触发器就开始工作了，通过调用Model层来完成对Model层的修改，然后Model层再去通知View层更新页面

##### **MVVM**：

Model和View之间没有直接相连，通过ViewModel进行联系的，Model和ViewModel之间有着双向绑定的关系，因此当Model中数据发生改变时，会触发视图的更新，View中用于交互操作而改变的数据也会在Model中同步

这种模式实现了Model和View的数据自动同步，因此开发者只需要注意数据的维护操作即可，而不需要自己操作DOM

​                   VM中有两个主要组成部分：

​                          监听器(Observe):对所有数据的属性进行监听和响应

​                          解析器(Compiler):将模板转换成虚拟函数或虚拟DOM

MVVM的优点：

1. 分离关注点
2. 双响应式编程

MVVM的缺点：

1. 复杂性：MVVM 的实现可能会涉及到大量的代码和文件，尤其是在处理复杂的用户界面和数据绑定时。这增加了项目的复杂性和维护的成本。
2. 过度设计：有时候为了实现 MVVM 的理念，开发者可能会过度设计和引入过多的抽象层级，导致代码过于复杂和冗余，增加了开发和维护的负担。
3. 性能开销：使用 MVVM 模式可能会引入一些性能开销。数据绑定和观察者模式的实现可能会导致一些额外的计算和内存消耗。
4. 调试困难：由于数据流动的复杂性，特别是双向数据绑定，调试 MVVM 应用程序时可能会比较困难。追踪数据变化和调试绑定错误可能需要花费更多的时间和精力。
5. 与传统开发方式的不兼容性：如果项目已经使用传统的开发方式或其他架构模式，迁移到 MVVM 可能需要进行大量的代码重构和调整，这可能会产生额外的工作量和风险。

**MVP**：与MVC的区别是Controller和Presenter,在MVC中使用观察者模式，MVC中Controller只知道Model层的接口，当用户与页面进行交互时，Controller通过调用Model层来完成对View层的更新，而MVP中View层的接口暴露给了Presenter，因此就可以实现View和Model的同步更新

## computed和watch的区别(两者都是用来处理数据响应式的)：

1. computed数据会进行缓存，只有所依赖的数据发生变化才会进行计算,watch不支持缓存，每次数据发生变化时都会重新进行计算
2. computed不支持异步，无法监听异步数据的变化,watch支持异步监听
3. computed 是以属性的形式定义的，在使用时可以像访问普通属性一样直接使用，watch是以选项的形式定义的，需要指定要监听的数据，以及变化后的回调函数

computed不支持异步和watch支持异步的原因：

​         computed不支持异步的原因：基于依赖的响应式进行更新和缓存，如果是异步的，就无法保证结果的真实性和可靠性；computed不会修改已有的数据，而是根据已有数据计算和处理，返回出一个新的派生数据，如果是异步的话就会对原有数据进行修改，破坏了数据的不可变性

​          watch之所以可以异步是因为在监听数据时，Vue.js提供了immidiate和handler函数，用来控制watch属性的执行方式，handler函数可以是同步的也可以是异步的，如果需要异步数据，可以在handler函数中使用asyns/await或返回一个promise对象来处理异步函数，监听函数接受两个参数，第一个参数是最新的值，第二个是旧值，所监听的数据必须是data中的数据或父组件传递过来的props中的数据，当发生变化时，会触发其他操作

## 插槽：默认插槽，具名插槽，作用域插槽

![img](https://feuux5hgzd.feishu.cn/space/api/box/stream/download/asynccode/?code=MjBmNmUxOTY1YWI3ZDU1OWJlZWYyOThkNDg4ZjI1NWZfSmFjdDkySjZsRzFzcWJwOHBQcWVsU2FPV1dZSjQ1R1BfVG9rZW46Vk0yMWJSaElab0k3WGV4WXh4b2NkcXBSbkFhXzE2OTk1MzY0ODc6MTY5OTU0MDA4N19WNA)

**插槽：父组件向子组件的指定位置插入****HTML****结构**，插槽有三种：默认插槽，具名插槽,作用域插槽

Vue 3 中的插槽使用了新的 `<template v-slot>` 语法，而不再使用 Vue 2 中的 `v-slot` 或 `slot-scope`。这一改变使得插槽的使用更加直观和一致。

​     1.**默认插槽**：默认插槽是在子组件中未命名的插槽。它允许你将内容插入到子组件的默认位置。在子组件的模板中，可以使用 `<slot>` 元素来定义默认插槽的位置

```JavaScript
父组件中：
   <Child>
      <div>
         html结构
      </div>
   </Child>
子组件中：
   <template>
      <div>
      <!--定义插槽：提前挖了一个坑，等着去放-->
        <slot></slot>
      </div>
   </template>
```

  2.**具名插槽：**便于区分不同的插槽，允许你在父组件中**指定**插入到子组件中具体位置的内容。通过 `name` 属性指定插槽的名称使用 

```JavaScript
父组件：
   <Child>
     <div slot="center"></div>
     <div slot="footer"></div>
   </Child>
子组件中：
   <template>
      <slot name="center"></slot>
      <slot name="footer"></slot>
   </template>
```

  3.**作用域****插槽**：子组件可以在插槽中定义自己的模板，并且可以访问父组件中的数据

父组件中使用 `<template>` 标签，并使用 `v-slot` 指令来定义插槽的名称。在子组件中，可以使用具名插槽的方式接收父组件传递的数据。

## v-if,v-show的区别：

   1.v-if:动态的向DOM树中添加或删除DOM元素，v-show是通过设置DOM元素的display属性控制显示与隐藏

   2.v-if是惰性的，如果初始条件为假，则什么也不做，为真才会进行编译。v-show无论条件真假，都会编译然后缓存，DOM元素会被保留

   3.v-if适合运营条件不大改变，v-show适合频繁切换

   4.v-if有更高的切换消耗，v-show有更高的初始渲染消耗

  **工作原理**：

​      v-if:当条件为真时，元素会被渲染到DOM中，条件为假时，元素从DOM中移除

​      v-show:动态的修改元素节点的CSS属性，当条件为真时，移除节点的display:none样式，当条件为假时，添加display:none属性

​     v-html:将一个带有HTML结构的字符串解析插入到元素内部

## v-model:双向绑定：用在表单元素或组件中实现双向数据绑定

使用 "v-model" 指令，可以将表单元素的值与 Vue 实例的数据属性进行绑定，从而实现数据的双向绑定。当表单元素的值发生变化时，Vue 实例的数据也会相应地更新；反过来，当 Vue 实例的数据发生变化时，表单元素的值也会更新。

​    **在表单元素中**：v-model会给表单元素自动添加value属性和input属性，实现两者的同步更新

​    **在组件中**，v-model会调用组件的value属性和input属性：在自定义组件的props中声明一个名为value的属性，并在组件内部使用该属性来显示值，并通过$emit方法触发input事件来传递新的值给父组件

   v-model的语法糖是v-bind和v-on的结合，

​      使用v-bind:将数据属性的值绑定在value属性上

​      使用v-on：用于监听input事件，并将用户输入的新值赋给message

## nextTick:返回一个Promise对象，可以使用then()方法来处理异步结果

   为什么会有nextTick():

​     在Vue中，数据发生变化时会自动渲染视图，并更新DOM，但是由于Vue是异步更新DOM的，因此如果在修改数据后立即访问DOM可能会得到旧的结果

   语法：this.$nextTick(回调函数)

   作用：在下一次DOM更新结束后执行其回调函数

   使用场景：

​       1.当数据改变后，要基于更新后的DOM进行某些操作时，要在nextTick所指定的回调函数中执行

​       2.在生命周期created()钩子中进行DOM操作，也要放在$nextTick函数中(因为在create钩子函数中，页面的DOM还没有渲染，如果此时要操作DOM元素，所以应放在$nextTike函数中)

## data为什么是一个函数而不是一个对象：

​    数据的独立性：如果data是一个对象，那么所有组件实例都会共享同一个对象，一个组件实例的状态发生变化时会影响所有组件实例，造成数据污染，当data是一个函数时，每个组件实例都会有一个自己独立的数据对象，保证数据的隔离性。

## SPA和MPA

SPA（单页应用）和MPA（多页应用）是两种常见的前端应用架构模式，它们有以下区别：

![img](https://feuux5hgzd.feishu.cn/space/api/box/stream/download/asynccode/?code=YTVlNjhiYWJlNjIxNzQxM2FiZjE4ODJhNTEwY2E2ZWNfRFBENHFCYnUyU28zOFA4YUNxRkhGVE9qTXZGVjlIa1RfVG9rZW46TnNsaGI5d2xub0NLSDF4Q0V2YmN5MUJ6bnloXzE2OTk1MzY0ODc6MTY5OTU0MDA4N19WNA)

1. **架构模式：**
   1. SPA：SPA 是指整个应用只有一个 HTML 页面，页面内容的变化通过 JavaScript 动态加载和渲染，通常使用前端框架（如 React、Vue 或 Angular）来实现。SPA 通过 AJAX 技术从后端获取数据，然后在前端进行动态更新，用户在使用应用时不需要重新加载整个页面。
   2. MPA：MPA 是指应用由多个独立的 HTML 页面组成，每个页面都有自己的 URL，并由后端服务器进行渲染和返回。每次用户导航到新页面时，会触发整个页面的重新加载。
2. **渲染速度：**
   1. SPA：SPA 的初次加载可能会比 MPA 慢，因为需要下载整个应用的 JavaScript 代码。但一旦应用加载完成，后续的页面切换通常会更快，因为只需要加载数据并更新局部内容，而不需要重新渲染整个页面。**有更高的初始化开销**
   2. MPA：MPA 的每次页面切换都需要重新加载整个页面，因此切换速度可能会比 SPA 慢。**有更高的切换开销**
3. **用户体验：**
   1. SPA：SPA 提供了更流畅的用户体验，因为页面切换时不需要重新加载整个页面，只有局部内容发生变化。这意味着用户可以在应用中进行快速导航和交互，不会出现页面闪烁或加载延迟的情况。
   2. MPA：MPA 的用户体验可能会受到页面加载时间的影响，每次页面切换都需要重新加载整个页面，可能会出现短暂的白屏或加载延迟

## Vue data中某一个属性的值发生变化时，视图会立即同步执行渲染吗？

   不会，Vue实现响应式不是在数据发生变化之后DOM立即变化，而是采用异步更新策略进行DOM的更新，意味着当数据发生变化时Vue会将更新操作放入一个事件队列中，在当前执行栈执行完成后才会进行异步更新，这样做的目的是将多个数据变化合并为一个更新操作，减少不必要的重绘和重新渲染，提高性能

## assets和static的区别：

​     **相同点**：两者都是存放静态资源的，项目中所需要的图片，字体图标，样式文件等

​     **不同点**：存放在assets中的静态资源在项目进行打包时，assets中存放的静态资源也会进行打包(所谓打包就是压缩体积，代码格式化)，压缩后的静态资源也会存放在static文件中跟着index.html一同上传至服务器。static中存放的静态资源不会走打包流程，直接进入打包好的目录，上传至服务器。避免了压缩直接上传，在打包时会提高一定的效率，但体积会大一点

## delete和Vue.delete的区别：

​     delete是js的一个内置功能，用于删除**对象**的属性

​     Vue.delete是Vue提供的一个方法，用于删除**Vue实例或响应式对象中的属性**，并触发响应式更新

## Vue模板编译原理：

​       vue中的模板template不能被浏览器编译，因为他不属于浏览器标准，所以需要将template转换成一个js函数，然后浏览器执行这样一个函数并渲染对应的HTML元素，这一个转换过程就称为模板编译。

​       **分为三个阶段**：解析，优化，生成(最终生成可执行函数render)

​           解析：使用大量的正则表达式对template字符串进行解析，将标签，指令，属性等转换为抽象语法树AST(保留了程序的结构)

​           优化：遍历AST，找到其中的一些静态节点进行标记，方便在页面渲染的时候进行diff比较时，直接跳过一些静态节点，优化runtime属性(runtime:程序运行时的执行环境和执行时期)

​           生成阶段：将最终的AST转化为render函数字符串

## SSR

服务端渲染，将Vue在客户端把标签渲染成HTML的工作放在服务端完成，然后再把html直接返回给客服端

​       优势：

​             1.更好的SEO(搜索引擎优化)

​             2.首屏加载速度更快

​      缺陷：

​           1.开发条件受到限制，服务器端的渲染只支持beforeCreate和created两个钩子

​           2.更多的服务端负载

## Vue的性能优化有哪些：

​        1.**编码阶段**：

​            尽量减少data中的数据，data中的数据都会增加getter和setter,回收集对应的watcher

​            使用v-if替换v-show

​            v-if和v-for不同时使用

​           防抖节流

​            SPA使用keep-alive缓存组件

​            图片懒加载

​            如果使用v-for给每项元素绑定事件时使用事件代理

​            第三方模块按需导入

​       2.**SEO****优化：**

​           预加载

​           服务端渲染SSR

## Vue初始化页面闪动：

​    是指Vue.js应用程序初始化加载时，页面的内容在初始化状态和Vue.js完全加载和渲染之间发生的短暂的变化或闪烁

​      **出现页面闪动的原因：**

​               1.异步加载组件：如果应用程序中某个组件是异步加载的，在加载完成之前，该组件所占据的位置可能出现空白或默认内容，然后组件加载完成之后突然变成实际内容，此时可能出现页面闪动

​              2.数据绑定延迟：在Vue.js应用程序初始化时，数据的绑定可能需要一些时间来完成，在数据绑定完成之前，页面的初始状态可能不正确或不完整，然后在数据绑定完成后，页面的状态突然发生变化，导致页面闪动

​              3.初始样式未设置：如果在 Vue.js 初始化过程中，页面的初始样式未被正确设置或管理，那么在 Vue.js 加载和渲染完成后，页面的样式可能会突然发生变化，导致页面闪动

​      解决方案：

​             1.使用v-cloak指令：v-clock指令可以在Vue.js初始化页面时隐藏未编译的内容，直到Vue.js完全加载和渲染完成。通过为根元素或需要隐藏的元素添加v-cloak指令，并在CSS中定义相应的样式，可以避免页面闪动

```JavaScript
<div v-cloak>
   <!--页面内容-->
</div>
<style>
  [v-cloak]{
    display:none;
  }
</style>
```

​        2.异步加载组件：将初始加载的组件改为异步组件，通过将组件的加载推迟到Vue.js初始化完成之后再进行，减少页面闪动的可能性。

​        3.使用过渡效果：在组件加载和渲染完成后，可以通过添加过渡效果来平滑地进行页面变化，减少页面闪动。支持`<transition>`或`<transition-group>`组件来包裹需要过渡的元素

## v-if和v-for谁的优先级更高：

​       v-for的优先级更高，两者如果同时出现，则会先执行循环再判断条件

​      要避免这种情况，我们可以在外层嵌套template,在这一层上进行v-if,然后在内部进行v-for循出现在内部，或者可以通过计算属性提前过滤掉那些不需要显示的项。

## keep-alive

作用：

   如果需要在组件切换时，保存一些组件的状态防止多次渲染，就可以使用keep-alive组件包裹需要保存的组件

​    如果为一个组件包裹了keep-alive,那么他会多出**两个生命周期**:deactivated和activated，同时beforeDestory和destoryed不会被触发了，因为组件不会被真正销毁

   当组件被换掉时，会缓存到内存中，触发deactivated生命周期；当组件被切换回来时，再去缓存中找这个组件，触发activated钩子函数

属性：

​    keep-alive有三个属性：

​         include：字符串或正则表达式，名字匹配的组件会被缓存

​         exclude:字符串或正则表达式，任何名字匹配的组件都不会被缓存

​         max:数字，最多可以缓存多少组件实例

keep-alive:实现过程

​         1.当keep-alive组件包裹的子组件第一次被渲染时，Vue.js会创建子组件的实例并调用其生命周期钩子函数

​         2.在子组件的created钩子函数中,Vue.js会将子组件的实例添加到内部的缓存中，并将其标记为已缓存状态

​        3.当子组件被缓存时，其他的生命周期钩子函数不会再次触发，而是通过调用activated和deactivited钩子函数来管理缓存的文件

​       4.当切换到一个之前被缓存的组件时，Vue.js会触发该组件的activated钩子函数，Vue.js会将缓存的组件实例从内部的缓存中取出来，插入DOM中，从而重新激活该组件

​       5.当切换到一个新组件时，Vue.js会触发前一个组件的deactivated钩子函数，将其从DOM中移除，但保留在内部的缓存中

LRU缓存策略：从内存中找到最久未使用的数据并置换新的数据

​       核心思想：如果数据最近被访问过，那么将来访问的几率也更高

## 生命周期

​    beforeCreate(创建前)：组件实例未创建，通常进行一些初始化操作

​    created(创建后)：可以调用methods中的方法，访问和修改data中的数据，可以通过computed和watch完成数据计算

​    beforeMount(挂载前)：此阶段可以获取到vm.el,但未进行挂载

​    mounted(挂载后)：已完成对DOM的挂载和渲染，此时打印vm.$el会发现之前的挂载点和内容已被替换成新的DOM

​    beforeUpdate(更新前)：此时View层还未更新，在beforeUpdate中再次修改数据，不会触发新的方法，可以用于获取更新前各种状态

​    updated(更新后)：完成对View视图的更新，若在update中再次修改数据，会再次触发更新方法(beforeUpdate,updated)

​    beforeDestory(销毁前):实例销毁前此时实例属性与方法可问。可进行一些定时器或订阅的取消

​    destoryed(销毁后)：销毁实例，但并不能清除DOM

## 路由：

#### 路由懒加载：

**使用动态导入：** 使用动态导入的方式，只有在需要时才会下载相应的组件代码。可以通过 JavaScript 的 `import()` 函数或Webpack的 `require.ensure` 来实现动态导入

```JavaScript
const Home = () => import('./views/Home.vue');
```

**使用异步组件（Async Component）：** 使用异步组件的方式也可以实现路由懒加载。可以通过 `Vue.component` 或 `Vue.extend` 方法创建异步组件，并在需要时使用 `component` 配置项指定异步组件。

```JavaScript
component: () => import('./views/Contact.vue')
```

#### 路由的两种模式：

hash和history,默认的路由模式是hash模式

hash()

​    是开发中的默认模式，他的URL带着一个#，例如：http://www.abc.com/#/vue,他的hash值是#/vue

   **特点**：hash值会出现在URL中，但不会出现在HTTP请求中，对后端完全没有影响，改变hash值，不会重现加载页面，hash也被称为前端路由，兼容性很好，低版本的浏览器也可以支持7

​     **原理**：使用onhashchange的好处就是在页面的hash发生变化时，无需向后端发送请求，window就可以监听事件的改变，hash值对应的URL会被记录下来，可以实现页面的前进与后退

```JavaScript
window.onhashchange = function(event){
   //获取新的hash值
   let newHash = location.hash;
}
```

 history模式：

​      需要后台配置，地址中无#号

​       history api分为两大部分，切换历史状态和修改历史状态：

​          修改历史状态：h5新增的pushState()和replaceState()方法，提供了对历史记录进行修改的功能，修改时不会向后端发送数据，使用场景：改变URL但不刷新页面，使用他们

​         切换历史状态：包括forward(),back(),go()对应浏览器的前进，后退，跳转

​     缺点：刷新页面时，没有对应的资源会显示404

##### $route和$router的区别：

区别：

  $route是一个用于获取当前路由信息的对象，包含了当前页面的路由信息，是只读的。  $router是一个用于进行路由导航的对象，可以通过调用其方法进行路由跳转和导航操作

**$route**：

  表示的是一个**路由对象**，包含了当前页面的路由信息，可以通过this.$route获取到当前的路由对象    **属性：**       path:当前路由的路径字符串       params：包含动态路由参数的对象。       query：包含查询参数的对象。       hash：URL的哈希部分。       fullPath：完整的URL路径，包括查询参数和哈希部分。       name：当前路由的名称

**$****router**

​      是Vue Router的**实例对象**    **方法：**      push(location)：导航到一个新的路由。      replace(location)：用新的路由替换当前路由。      go(n)：在路由历史记录中前进或后退n步。      back()：后退一步。      forward()：前进一步

#### 路由的定义方式：

##### 如何定义路由

Params

- 配置路由方式：/router/:id
- 传递方式：在path后面跟上对应的值
- 传递后形成的路径：/router/123
- 参数获取：$router.params.userId

```JavaScript
路由的定义：
index.js
{
  path:'/user/:userId',
  component:User
}
路由跳转：
this.$router.push({name:'John',params:{uname:wade}})
```

query方式

- 配置路由格式：/router，也就是简单配置
- 传递方式：对象中使用query的key作为传递方式
- 传递后形成的路径：/router?id=123

```JavaScript
路由的定义：
query:{
  name:'kobi',
  age:28
}
this.$router.push({name:'John',query:{uname:wade}})
```

##### params和query区别

![img](https://feuux5hgzd.feishu.cn/space/api/box/stream/download/asynccode/?code=NjMzMmEzZWU2MTA1M2I2NzU2ODUxMGJiYzE4MWI4Y2VfbnBMalFzdUN2MGVKNldkWDh2Tm5pVGlwV1prNWRISklfVG9rZW46S3NnUmIzT3I2b0NLQzV4SnZIamM5MnF1bjNkXzE2OTk1MzY0ODg6MTY5OTU0MDA4OF9WNA)

1. **位置不同**：params 参数出现在 URL 路径中，而 query 参数出现在 URL 的查询字符串中。
   1. params 参数示例：`/users/:id`
   2. query 参数示例：`/users?id=123`
2. **语法格式不同**：params 参数使用冒号（`:`）或大括号（`{}`）来表示参数占位符，而 query 参数使用键值对的形式出现在 URL 的查询字符串中。
   1. params 参数示例：`/users/:id`
   2. query 参数示例：`/users?id=123`
3. **传递方式不同**：params 参数通常用于传递路由中的动态参数，它们直接嵌入在 URL 中，可以在路由处理时方便地提取和使用。query 参数通常是可选的，并且可以通过 URL 的查询字符串添加，用于传递额外的参数和过滤条件。
4. **编码方式不同**：params 参数会经过 URL 编码，以确保参数值在 URL 中的合法性。而 query 参数也可以进行 URL 编码，但在实践中，常常使用 URL 编码之后的形式，例如 `?q=%E4%B8%AD%E6%96%87`。
5. **使用场景不同**：params 参数适用于表示一种层级关系，例如展示用户详情页 `/users/:id`，其中的 `:id` 表示具体的用户 ID。query 参数适用于传递一些额外的、可选的参数，用于过滤、排序、分页等操作。

​      路由参数：params:以冒号（:）开头，用于传递特定的数值或标识符，查询参数

​      作用：用于标识资源或唯一标识符，通常在URL路径中直接体现，适用于实体的特定标识或标志

```JavaScript
//路由定义
{
  path:'/user/:id',
  component:User
}
//访问路径
'/user/123'
//获取参数
this.$route.params.id
```

查询参数：query:查询参数是以问号（?）开始的键值对形式，用于传递附加的非必要参数，查询字符串

​         查询参数可以在URL中任意顺序出现，多个查询参数之间使用`&`符号分隔

​          作用：查询参数用于传递附加的可选参数，通常以键值对的形式在URL中出现，适合用于控制和筛选资源的不同展现方式

```JavaScript
//访问路径：
'/search?keyword=vue&page=1'
//获取参数：
this.$route.query.keyword //'vue'
this.$route.query.page //1
```

#### Vue-router路由钩子：

![img](https://feuux5hgzd.feishu.cn/space/api/box/stream/download/asynccode/?code=ZTY0MWMzYzNhMzFkMmJhMWFmYzhlNDc5YTZiODM5YWFfbVEzUElTeTNSeGNwTGFVNnA3NWhlSnluWmo2UDN5R1RfVG9rZW46V29ScGJyanRLb2MwTG54Q3NicWM4WHhWblhmXzE2OTk1MzY0ODg6MTY5OTU0MDA4OF9WNA)

```JavaScript
组件内钩子
to:表示即将要进入的路由
from:正要离开的路由
next:是一个函数，用于控制路由跳转行为
```

 

## Vuex

暂时无法在飞书文档外展示此内容

应用程序开发的状态管理模式，每一个Vuex应用的核心都是store(仓库)，里面存放了应用程序中的大部分状态，改变store中状态的唯一途径就是显式地提交(commit)mutations

属性

​     State,Getter,Mutation,Action,Module

action和mutations的区别

​       a.对状态的修改方式不同：mutations用于修改Vuex store中的状态，接受的必须是同步函数,他接受state作为第一个参数，而action可以执行异步操作，他通过异步方式来触发mutations中的函数，它接收一个与store实例具有相同方法和属性的context对象，可以通过context.state和context.getters来获取state和getters

​      b.调用方式不同：mutations中的函数只能通过commit()方法来调用，而actions中的函数可以通过dispatch()方式来调用

​     c.作用不同：mutations主要修改Vue store中的状态，而actions封装业务逻辑和异步操作

​      d.视图更新时，先触发actions,actions再触发mutations

​            mutations的参数是state,它包含store中的数据；actions的参数是context,他是state的父级，它包含state,getters(actions.getters返回的是计算后的状态)

Vuex和localStorage的区别：

​     a.存储位置：Vuex存储在内存中，localStorage以文件的方式存储在本地，Vuex的状态只在当前页面的生命周期内有效，而localStorage中的数据可以在多个页面之间共享

​     b.数据类型和大小：Vuex中的状态可以是任意类型的数据，包括字符串，数组，对象等，它中的状态大小受内存限制；localStorage中只能存储字符串类型的数据，因此需要进行序列化和反序列化，它存储的数据大小受浏览器的限制

​    c.状态管理方式：Vuex包含了状态的读取，修改和监听，而localStorage只提供了简单的存储和读取功能

​     d.应用场景：Vuex用于组件间传值，localStorage用于跨页面传递数据，Vuex能做到数据的响应式，localStorage不能

​     e.永久性：刷新页面是vuex存储的值会丢失，localStorage不会 

## 虚拟DOM

##### 什么是虚拟DOM：

​         虚拟DOM树是以js对象的形式表示整个DOM结构通过事务处理机制，将多次DOM修改的结果一次性的更新到页面上，减少页面的渲染次数，减少渲染DOM的重绘重排操作，提高渲染性能。

过程：在代码渲染到页面之前，vue会把代码转换成虚拟DOM-->以对象的形式来描述真实的DOM结构-->最终渲染页面。在每次数据发生变化前，虚拟DOM都会缓存一份，变化之时，现在的DOM与缓存的DOM通过diff算法进行比较

##### 为什么会有虚拟DOM：

因为我们如果直接操作真实DOM的话会带来性能问题

##### **什么样的性能问题呢？**

1. 重绘和重排：频繁的操作真实DOM，会导致大量的重绘和重排
2. 占用大量的内存：真实DOM是占用内存的，当频繁地创建，修改和销毁DOM元素时，会增加内存的占用量。

##### 虚拟DOM的解析过程：

1. 构建虚拟DOM树：在应用初始化渲染时，首先需要构建虚拟DOM树。虚拟DOM树就是以js对象的形式来表示整个DOM树的结构(包含元素节点，文本节点，属性以及他们的子节点。构建虚拟DOM树的过程通常是递归遍历实际DOM树，并将每个节点转换为对应的虚拟DOM节点对象)
2. Diff算法：在数据发生变化时，生成一个新的虚拟DOM树。使用Diff算法，找出新旧DOM树之间的差异
3. 生成差异操作：根据Diff算法的比较结果，生成一组描述差异的操作。这些操作可以是插入、删除、替换和更新等。例如，对于新增的节点，会生成插入操作；对于移除的节点，会生成删除操作；对于属性或文本内容的变化，会生成更新操作。
4. 应用差异操作：将生成的差异操作应用到实际DOM上，完成视图的更新

​    页面渲染的流程：

​         解析HTML-->生成DOM-->生成CSSOM-->Layout-->Paint-->Compiler

​       CSSOM:是用于操作和管理CSS样式的API

​        Layout:是页面的布局，即如何组织和排列页面的元素

​        Paint是将页面的元素转换为像素，形成最终的视觉效果

​        Compiler:将HTML，CSS，JS转换为可以在浏览器中渲染的页面

​       修改DOM时真实DOM操作和虚拟DOM的过程:

​              真实DOM：生成HTML字符串+重建所有的DOM元素

​              虚拟DOM：生成vNode+DOMdiff+必要的dom更新(vNode是指组件的结构和状态)

​          (虚拟DOM在虚拟DOM和真实DOM直接进行切换时是比较消耗性能的，但是通过差异计算和要优化算法减少了对真实DOM的操作，从而提高性能)

​       1.性能优化：通过比较新旧DOM的差异，最小化对真实DOM的操作

​       2.组件化开发：虚拟DOM与组件化开发相结合，使开发人员将页面拆分成独立的组件，每个组件都有自己的虚拟DOM，提高代码的可维护性和复用性

​       3.跨平台开发：可以使用相同的代码库在多个平台上构建应用程序，通过使用虚拟DOM转化为不同平台的原生代码，实现跨平台的兼容性，提高代码的复用性和开发效率

​      4.简化开发：虚拟DOM可以使用声明式的方式来描述页面结构和交互逻辑

​      5.单向数据流：虚拟DOM采用了单项数据流的方式，即数据从父组件流入子组件，子组件不能直接修改父组件的内容，这种数据流的清晰性使得代码的依赖关系更加可控，减少了代码的耦合度

##### diff算法：

​        比较两个树结构之间的差异，通过比较两个树相应位置的节点，找出差异的部分，避免对整个树进行构建

​     **步骤**：

​         1.比较根节点：首先去比较新旧两棵树的根节点，如果根节点类型相同则直接进行下一步，如果根节点类型不同，则替换整棵树

​         2.深度优先遍历：从根节点开始，对新旧两棵树进行深度优先遍历，比较相应位置的节点

​         3.节点比较：对于相同位置的节点进行比较，比如节点的类型，key,属性等

​         4.更新策略：根据节点的比较结果采取不同的更新策略：

​                           如果节点需要更新，则更新节点的属性和内容

​                          如果节点类型不同，则直接替换节点

​                          如果在新树中没有该子节点，则移除节点

​                          如果节点在旧树中不存在，则直接则添加节点

​      5.递归处理：对节点的子节点进行递归处理，重复上述操作，直到遍历完整棵树

##### 虚拟DOM节点都可以有哪些属性：

1. 标签名(tagName):表示虚拟DOM节点的标签名，如"div","span"
2. 属性(props):表示虚拟DOM节点的集合，是一个对象，对象内部是以键值对的形式表示的，如{class:'box',id:'container'}
3. 子节点(children):表示虚拟DOM节点的子节点集合，可以是其他的虚拟DOM节点或文本节点，是以数组的形式表示，如[{tagName:'p',children:['hello']},{tagName:'span',child:['world']}]
4. 文本内容(text)：表示虚拟DOM节点的文本内容，如'Hello World'
5. 键(key):用于在列表渲染中唯一的标识虚拟DOM节点的唯一性，键的作用是帮助Diff算法更加准确地去识别节点的变化，从而实现高效的更新。

##### 真实DOM可以有哪些属性

1. nodeName:标签名
2. nodeType:DOM节点的类型
3. nodeValue：值，适用于文本节点
4. parentNode：DOM结点的父节点
5. childNodes：DOM节点的子节点列表
6. firstChild,lastChild
7. innerHTML:DOM节点内部的HTML内容
8. style：样式属性
9. id,class

## Vue中key的作用：

在 Vue.js 中，"key" 是用于**帮助 Vue 识别和跟踪虚拟** **DOM** **中的节点的特殊属性**。"key" 属性在 Vue 的列表渲染、条件渲染和动态组件等场景中起着重要的作用。

当 Vue 更新虚拟 DOM 时，它会尽量复用已存在的 DOM 元素，而不是重新创建。在列表渲染中，Vue 使用 "key" 属性来确定每个节点的身份，从而在更新过程中进行优化。

以下是 "key" 属性的作用：

1. 唯一标识："key" 属性用于唯一标识虚拟 DOM 中的每个节点。通过给每个节点分配一个唯一的 "key" 值，Vue 可以识别出每个节点的身份。
2. 重用节点：当列表中的数据发生变化时，Vue 会尽量复用已存在的 DOM 节点，而不是重新创建。Vue 会根据 "key" 属性的值来判断哪些节点需要更新，哪些节点需要新增或删除。
3. 提高性能：使用 "key" 属性可以提高列表渲染的性能和效率。由于 Vue 可以识别节点的身份，它只会对需要更新的节点进行操作，而不是对整个列表进行重新渲染。

**在Vue中使用key作为唯一标记，可以使diff操作更准确，更快速地进行比较**

​      1.v-if:作用就是根据条件的真假来决定渲染还是销毁，如果没有key属性，Vue将元素视为匿名的占位符，如在切换前后有相同的元素，那么这个元素就会被复用，如果是相同的input元素，那么切换前后用户的输入不会被清除掉，这是因为Vue.js在切换时尽量的保存元素的状态。

​       因此使用key来作为属性标识符，识别和跟踪元素地身份，此时v-if在切换元素时，Vue.js会根据新旧元素的key值来判断他们是否相同，如果key不同，则会销毁旧元素并创建新元素，如果key值相同，则会更新元素的属性和内容但并不会复用旧元素。

​     2.v-for：识别和跟踪每个节点的身份，以便进行高效的列表渲染和更新

​        使用key的作用：

​                 1.节点的追踪和复用：当列表数据发生变化时，Vue会根据节点的key属性判断节点那些是新增，那些是更新的，通过对节点的复用，减少了对DOM的操作

​                2.节点排序优化：如果列表中的节点顺序发生变化时，为每个节点提供唯一的key属性帮助跟踪节点的位置变化

​                3.有自己的作用域：使用key确保了每个节点有自己独立的作用域，比如在输入框中，每个节点有自己的作用域，输入框的值可以与每个列表进行关联，不会相互干扰。

​               4.避免警告：不使用key会导致渲染结果和状态错误

​                       如：1.错误的节点复用

​                             2.不稳定的状态：如果没有唯一的key属性，可能出现同一个数据项在列表的不同位置创建和销毁组件实例，导致状态丢失或混乱

​                             3.输入框和表单问题：可能导致输入框中的值出现错误的绑定或相互干扰，在Vue.js复用元素时可能将原始输入框的值保留在新的输入框

​                           4.性能下降：无法正确地追踪节点的变化和重用

## 为什么不建议使用index作为key:

​       使用index作为key和没写基本上没区别，因为数组地顺序无论怎么颠倒，index都是0,1,2这样排列。导致Vue会复用错误的旧子节点

1. **唯一性问题**：索引（`index`）并不保证在不同的渲染中是唯一的。在列表操作中，如果插入、删除或重新排序列表项，索引可能会发生变化，导致 `key` 不再唯一。这可能会导致一些意外的问题，如组件状态混乱、错误的重新渲染等。
2. **稳定性问题**：索引（`index`）不会受到列表项内容的影响，而仅仅是一个递增的计数器。如果列表项的内容发生变化，但索引没有变化，框架可能无法正确识别和更新对应的列表项。
3. **性能问题**：使用索引（`index`）作为 `key` 可能会导致性能下降。框架在进行列表操作时，需要根据 `key` 来确定哪些组件需要更新或重渲染。如果使用索引作为 `key`，框架可能需要比较更多的组件来确定变化，从而降低了性能。

## 组件间通信

##### 一、通过 props 传参

- 子组件设置props属性，定义接收父组件传递过来的参数
- 父组件在使用子组件标签中通过字面量来传递值

```Plain
//子组件
props:{ name:String, data:{ type:Number, defalut:18, require:true } } 
//父组件
<Children name="hell0" data="18" />
```

##### 二、使用$emit 触发自定义事件

- 子组件通过$emit触发自定义事件，$emit第二个参数为传递的数值
- 父组件绑定监听器获取到子组件传递过来的参数

```Plain
//子组件 
this.$emit('add',18) 
//父组件
<Children @add="addNum(data)" />
```

##### 三、ref

父组件使用 ref 直接使用子组件中的数据

```Plain
<Children ref="child" />
console.log(this.$refs.child.name)
```

##### 四、EventBus （mitt.js）

Vue2 中使用 EventBus 即全局事件总线，但是在 Vue3 中官方推荐使用 mitt.js

```Plain
Vue.prototype.$bus = new Vue(); // Vue已经实现了Bus的功能

this.$emit('sendData'); //发布
this.$on('sendData', this.getDate); //订阅
```

##### 五、依赖注入（provide / inject）

该方法可以用与祖孙组件以及父子组件之间的传递，适用于层数较深时的数据传输，依赖注入所提供的属性是**非响应式**的。

- provide 钩子用来发送数据或方法
- inject钩子用来接收数据或方法

```Plain
//父组件 
procide(){ return { num:11, data:this //提供父组件的所有属性 } }
//子组件 
inject：['num','data'] //接收
console.log(this.data) //父组件的所有属性
```

##### 六、$attrs / $listeners

- $attrs：继承所有的父组件属性（除了 prop 传递的属性、class 和 style ），一般用在子组件的子元素上
- $listeners：该属性是一个对象，里面包含了作用在这个组件上的所有监听器，可以配合 v-on="$listeners" 将所有的事件监听器指向这个组件的某个特定的子元素。（相当于子组件继承父组件的事件）

```Plain
//父组件
<template>
  <div>
    <Children @sendChild="sendChild" name="hello" />
  </div>
</template>
  //子组件
<template>
          <div><Child v-on="$listeners" v-bind="$attrs" /> //可将父组件的数据传递到下一层</div>
</template>
  
    //子孙组件
  <script>
    export default {
      mounted() {
        console.log(this.$listener, this.$attrs); //sendChild   name
      },
    };
</script>
```

##### 七、$parent / $children / $root

- 使用$parent可以让组件访问父组件的实例（访问的是上一级父组件的属性和方法）
- 使用$children可以让组件访问子组件的实例，但是，$children并不能保证顺序，并且访问的数据也不是响应式的。
- 使用$root 访问根组件的实例

```Plain
//父组件
<script>
export default {
    mounted() {
        console.log(this.$children[0].message); //通过获取子组件的实例获取里面的属性
    },
    data() {
        return {
            msg: 'hello',
        };
    },
};
</script>
//子组件
<script>
export default {
    mounted() {
        console.log(this.$parent.msg); // 通过获取父组件的实例获取里面的属性
        console.log(this.$root); //根组件的实例
    },
    data() {
        return {
            message: 'world',
        };
    },
};
</script>
```

##### 八、 VueX / Pinia

使用状态管理工具进行数据传递