---
icon: edit
date: 2024-03-07
category:
  - 面试考核总结
tag:
  - 面试题
star: 40307
sticky: true
copy.disableCopy: true
---

# AST抽象语法树

## 什么是AST？

AST是抽象语法树（Abstract Syntax Tree的缩写，AST），它是一种层次化的语法表现（实质就是一个**JavaScript对象**），根据编译语言的语法呈现源代码结构的一种**树状数据结构**，每个AST节点对应源代码中的一项。它是源代码经过解析器（Parser）解析后生成的一种**中间表示形式**。

## AST树主要用来干什么

<!-- more -->

### JavaScript转换编译执行

### 代码压缩

### CSS预处理器

### ESlint

### Pretiier

### React、Vue、api升级

## JS编译解析为机器码的过程

![image-20240310193701574](./assets/image-20240310193701574.png)

### 第一步：词法分析

将代码按照定义的规则组合成标记，会删除空格、注释等，生成token列表（一维数组）。



### 第二步：语法分析

将词法分析出来的数组转化成树形表达形式，同时验证语法错误



### 第三步：AST解析为字节码

最终字节码经过V8引擎优化，最终生成可机器可执行的机器码
