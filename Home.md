## 简介
媒体盒子是一个插件化的媒体容器，类似微信与微信小程序，不同的是更专注于数据，并且编写更简单，性能更好。

开发者只需要引用插件API然后根据插件系统要求简单编写一下数据解析就能得到一个完整功能的APP。

## 插件开发要求
插件需要使用**Kotlin**编写，主要是每个页面数据组件获取数据的方法是```suspend```的，如果需要的话也可以使用Java编写，只是在返回数据的地方要用```suspendCoroutine```等**包裹**。

## 相关资源
* [媒体盒子APP](https://github.com/RyensX/MediaBox)
* [插件API](https://github.com/RyensX/MediaBoxPlugin)
* [官方插件仓库](https://github.com/RyensX/MediaBoxPluginRepository)

数据解析方面只需要会简单爬虫即可，开发时可以使用[WebUtil](https://github.com/RyensX/MediaBoxPlugin/blob/dev/pluginApi/src/main/java/com/su/mediabox/pluginapi/util/WebUtil.kt)辅助，轻松获取数据。

## 使用案例
见[官方网站](https://ryensx.github.io/MediaBoxPluginRepository/)上的所有插件