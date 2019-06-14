Welcome to the rukutest wiki!

V1.0.3:

1.前端实现文章列表和详细页，使用wxParse插件实现在小程序中解析html；

2.在WP中使用rest_prepare_post hook添加缩略图输出（如果没有缩略图则使用文章中第一张图片）

3.在web-view中无法加载非绑定公众号文章错误依然触发bindload事件，不会触发binderror事件