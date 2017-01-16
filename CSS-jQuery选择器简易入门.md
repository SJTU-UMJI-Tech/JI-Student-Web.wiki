在html中每个元素上都有一些属性供CSS和DOM选择器选择，jQuery是一个库，将复杂的js DOM选择器语法封装为类似CSS的简单语法，虽然降低了一部分效率，但由于调用方便被广泛使用

本教程将css和jQuery选择器一起介绍，便于前端开发的入门

[CSS详细教程传送门](http://www.w3school.com.cn/css/index.asp)

## id选择器
在所有html元素上都可以加入id属性，选择时在前面加上#即可
```
<div id="example-id"></div>
css: #example-id {...}
jQuery: $("#example-id")
```
id在一个html文档中必须是唯一的，如果出现重复（一定不要这么做），一般返回第一个值

## class选择器
在所有html元素上都可以加入class属性，选择时在前面加上.即可
```
<div class="example-class"></div>
css: .example-class {...}
jQuery: $(".example-class")
```
一个元素可以有任意多数量的class值，多个元素可以使用同样的class值
```
<div class="example-class-1 example-class-2"></div>
<div class="example-class-1"></div>
<div class="example-class-2"></div>
css: .example-class-1 {...} /*返回第一和第二个元素*/
jQuery: $(".example-class-1") /*同上*/
css: .example-class-2 {...} /*返回第一和第三个元素*/
jQuery: $(".example-class-2") /*同上*/
css: .example-class-1.example-class-2 {...} /*返回第一个元素*/
jQuery: $(".example-class-1.example-class-2") /*同上*/
```
若选择到多个元素，css将应用到每个元素，jQuery也将对每个元素进行操作，也可以使用each进行遍历（请参见jQuery事件简易入门）
