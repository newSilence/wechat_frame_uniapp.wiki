> # 调试
### 1、安卓调试
1、假如想使用演示模版，可以创建一个，并在项目的app.vue中引入
```
    <style>
        @import './common/uni.css';//在app.vue的同级目录下创建common文件夹，将模版的uni.css复制到项目的common文件夹里
    </style>
```
2、引入自定义图表库
使用阿里图标，将选择好的图标下载到本地，只用iconfont.css文件即可，要删除该文件里一些字段
```
    <style>
        @import './common/iconfont.css';//在app.vue的同级目录下创建common文件夹，将模版的uni.css复制到项目的common文件夹里
    </style>
```
3、动画库（animate.css）
下载动画、复制到common下
```
    <style>
        @import './common/animate.css';//在app.vue的同级目录下创建common文件夹，将模版的uni.css复制到项目的common文件夹里
    </style>
```
<view class="animated fade"></view>

4、配置全局样式
