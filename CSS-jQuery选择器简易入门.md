在html中每个元素上都有一些属性供CSS和DOM选择器选择，jQuery是一个库，将复杂的js DOM选择器语法封装为类似CSS的简单语法，虽然降低了一部分效率，但由于调用方便被广泛使用

本教程将css和jQuery选择器一起介绍，便于前端开发的入门

[CSS详细教程传送门](http://www.w3school.com.cn/css/index.asp)

## 标签选择器
所有html元素都有标签，通过标签可以选择元素
```
<div><p>text</p></div>
<div>example</div>
<p>text-2</p>
css: div /*选择所有标签为div的元素，第一个元素为<div><p>text</p></div>，第二个为<div>example</div>*/
jQuery: $("div") /*同上*/
css: p /*选择<p>text</p>和<p>text-2</p>*/
jQuery: $("p") /*同上*/
css: div p /*选择<p>text</p>*/
jQuery: $("div p") /*同上*/
```

## 上下文选择器
上下文选择器通过在多个选择器之间加一个空格来选择子元素，先选择匹配第一个选择器的所有元素，然后在这些元素中应用第二次选择器，直到应用全部选择器，具体例子参见上面的标签选择器，不再赘述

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




