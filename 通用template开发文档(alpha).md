在新版`inspinia`中，所有页面元素通过`handlebars.js`加载
加载通用模板样例如下：
```
var source = $("#template-id").html();
var template = Handlebars.compile(source);
var config = {...}; // 模板配置信息
$("#target-id").html(template(config));
```
在通用模板中加载自定义模板需要使用partial并传入通用模板
```
Handlebars.registerPartial('template-name', $("#custom-template-id").html());
```

目前共有两种通用模板（持续增加中）
## ibox 模板
ibox是网站中最常用的元素模板，其配置如下（持续更新中）
```
var config = {
    "id": "element-id", // 插入元素的id
    "title": "TITLE" // 标题
    "tools": // 右上角工具框配置（暂未完成）
    "body": [...] // 主体内容
};
```
### body属性
这是一段样例代码
```
"body": [{
    "template": "article", // 指定template属性后，将使用之前初始化为该名字的partial
    "data": <?php echo $terms_body?> // data属性将作为参数传入自定义template中
}, {
    "center": true, // 是否居中
    "html": '<button id="btn-agree" class="btn btn-primary" type="button" data-toggle="modal" data-target="#modal-agree"><i class="fa fa-check"></i>&nbsp;Agree</button>'
    // 指定html属性后，将直接插入html
}]
```
body数组中的每个元素将作为独立的内容插入ibox，元素间会添加一条横线`<hr>`

## modal 模板
modal是一个常用的模态框/对话框模板，可以在button等元素上绑定直接使用
```
<button id="btn-agree" class="btn btn-primary" type="button" data-toggle="modal" data-target="#modal-agree">
```
其配置如下
```
config = {
    "id": "modal-agree", // 插入元素的id
    "header": {"title": "Confirmation"}, // 标题
    "body": [{
        "html": "<h3><strong>I've read the terms of service and I agreed about all of the items.</strong></h3>"
    }], // 和ibox一致
    "footer": [{
        "button": { // 添加一个按钮
            "id": "modal-agree-btn-close", "text": "Close", // 文本内容
            "type": "white", // 按钮类型，这里会转为btn btn-white
            "close": true // 是否可以用来关闭modal
        }
    }, {
        "button": {
            "id": "modal-agree-btn-confirm", "text": "Confirm",
            "type": "primary", "href": "<?php echo base_url();?>" // 超链接
        }
    }]
};
```