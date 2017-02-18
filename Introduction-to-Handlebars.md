## Handlebars 基础语法

[官方文档](http://handlebarsjs.com/)（在此理解基础语法的基础上，建议详细阅读官方文档中关于`Partial`, `Helper`，`Path` 的部分）

### {{}}
在模板中除了使用普通html，可以使用`{{...}}`进行特定的操作

使用`{{value}}`可以输出索引为value的变量内容（但某些html标签会被处理）

使用`{{{value}}}`可以直接输出索引为value的变量的原有内容

### if
```
{{#if condition1}}

{{else if condition2}}

{{else}}

{{/if}}
```
if只能判断condition1这个索引是否存在，而不能和其他变量进行比较

### with

```
{{#with condition}}

{{/with}}
```
with的好处是可以在块中直接访问condition的子属性，同时可以用`{{this}}`获取condition本身

### each
```
{{#each value}}

{{/each}}
```
each是一个简单的foreach循环，相当于对数组每个元素进行一次with操作

### paths
使用路径功能可以获取当前数据层次上层或下层的数据，类似于文件系统，如
```
../../a/b/c  取得祖父级元素data=this.parent.parent，然后返回data.a.b.c
./a/b        取得当前元素this，然后返回this.a.b
a/b          同上
a.b          同上
```
ps. 在模板中使用 `{{this}}` 即可获得当前元素

### partial

在模板中可以使用
```
{{> partial-name argument}}
```
调用被注册为 `partial-name` 的另一个模板，并将 `argument` 作为参数传入

## Handlebars  在本项目中的初始化和调用

首先需要初始化 Handlebars 运行时库
```
const Handlebars = require('handlebars.runtime');
```
然后使用以下方法调用模板
```
let template = require('...');
let config   = {title: "My New Post", body: "This is my first post!"};
let html     = template(context);
```
+ 首先使用require方式将已经预编译的模板导入
+ 初始化传入模板的参数 `config`
+ 将 `config` 作为参数被传入模板，模板中进行参数的读取和判断，并输出html

模板也可以被初始化为partial以方便进行嵌套调用和递归迭代，在模板中的调用方法见上文
```
Handlebars.registerPartial('partial-name', require('...'));
```
此处使用require方式将已经预编译的模板导入，并将其注册为一个partial，此类高阶用法请参阅 [官方文档](http://handlebarsjs.com/)

## 本项目中模板使用说明

每个handlebars模板单独保存为一个.hbs文件，保存在 `templates/模块名` 文件夹下  
每次修改模板文件后，需要运行
```
node deployment/template.js [模块名]
```
编译该模块所有模板，同时如果在生产环境，或是加入了新的模板，请运行
```
npm run compile:build
```
以生成新的 `app.*.js` 文件，在生产环境下还需重新上传 `js/app.production.min.js` 和 `dist/js/templates` 以更新远程文件