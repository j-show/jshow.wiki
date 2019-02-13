# 欢迎访问 jShow 中文Wiki

jShow是一个**开放式工具框架**。他被设计成同时支持`WebBrowser`、`Node.js`环境，它由`核心工具库`及`外挂组件`组成。

- **`核心工具库`** 提供多种便捷的工具函数，他就像一个瑞士军刀，能帮助你简化代码，任何人都能用它创建属于自己的**工具库**，我们鼓励大家提交代码来丰富完善工具库。
	- [`核心函数`](https://github.com/j-show/jShow/wiki/CTL_core_zh) 基础函数库，用于各种简单、复杂类型判断
	- [`类扩展`](https://github.com/j-show/jShow/wiki/CTL_class_zh) 扩展基础类结构，完善事件、异常等操作方式
	- [`异步扩展`](https://github.com/j-show/jShow/wiki/CTL_async_zh) 扩展异步函数，定义通用异步代码编码规范

- **`外挂组件`** 自动识别环境模式，遵循轻组件原则，按需加载以下组件
	- [`模块加载`](https://github.com/j-show/jShow/wiki/EC_cmd_zh) 模块化开发框架，以async函数为核心，异步加载页面模块
	- [`前端路由`](https://github.com/j-show/jShow/wiki/EC_router_zh) 通过简单配置，建立前端路由结构，轻松开发单页应用
	- [`DOM操作`](https://github.com/j-show/jShow/wiki/EC_dom_zh) 简易DOM操作对象，全面兼容 [jQuery](https://jquery.com/) 操作方式
	- [`手势识别`](https://github.com/j-show/jShow/wiki/EC_gesture_zh) 针对Mobile端，通过设定将简单手势的串联识别，识别复杂手势
	- [`TCP服务`](https://github.com/j-show/jShow/wiki/EC_tcp_zh) 提供TCP 轻后端服务，继承数据流处理方案
	- [`HTTP2服务`](https://github.com/j-show/jShow/wiki/EC_http2_zh) 提供TCP/HTTP2 轻后端服务，全面兼容 [Koa@2](https://koajs.com/) 插件，集成多语言解决方案
