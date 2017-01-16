[详细教程传送门](http://handlebarsjs.com/)

所有handlebars模板应该被包裹在以下标签中
```
<script id="entry-template" type="text/x-handlebars-template">
  
</script>
```
每个模板单独保存为一个.hbs文件，保存在各模块的templates文件夹下

## 模板初始化和调用

```
var source   = $("#entry-template").html();
var template = Handlebars.compile(source);
var context = {title: "My New Post", body: "This is my first post!"};
var html    = template(context);
```
`context`作为参数被传入模板，模板中进行参数的读取和判断，并输出特定的内容

模板也可以被初始化为partial以方便进行嵌套调用和递归迭代，请参考template开发文档

## 模板基础语法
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