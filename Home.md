## 常见问题
问题1：使用OkHttp3在Android P 出现的错误：CLEARTEXT communication to host not permitted by network：

回答：使用OkHttp3做网络请求框架时，如果是http请求而非https请求，会导致请求失败，因为Android P之后系统限制了明文的网络请求，非加密请求会被系统禁止掉。详情请查阅：https://www.jianshu.com/p/fa6664cda808

## 未来计划
1. 上传下载功能
2. 参考项目：[RxHttpUtils项目](https://github.com/lygttpod/RxHttpUtils) 做优# 化。

## 思考
1. 是否使用公共参数/请求头可通过请求头动态配置
2. 新参数无法覆盖默认配置的参数，由于系统原因导致的问题。思考解决方案。
3. 网络请求生命周期的控制和收尾
4. 外部增加对OkHttpClient的扩展
