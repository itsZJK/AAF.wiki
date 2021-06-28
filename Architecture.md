# 使用 Kotlin 开发
# 整体思想遵循 Android 开发架构指南 [App Architecture.](https://developer.android.com/jetpack/guide)
## 最佳做法
> Activity 和 Fragment 应该尽可能保持精简。它们不应试图获取自己的数据，而应使用 ViewModel 执行此操作，并观察 LiveData 对象以将更改体现到视图中。

> 将数据逻辑放在 ViewModel 类中。ViewModel 应充当界面控制器与应用其余部分之间的连接器。不过要注意，ViewModel 不负责获取数据（例如，从网络获取）。但是，ViewModel 应调用相应的组件来获取数据，然后将结果提供给界面控制器。

> 使用 Repository 作为数据的来源，网络数据依赖于 Web API （我们使用 Retrofit 来创建 API 接口）。

> 避免在 ViewModel 中引用 View 或 Activity 上下文。如果 ViewModel 存在的时间比 Activity 更长（在配置更改的情况下），Activity 将泄漏并且不会获得垃圾回收器的妥善处置。

> 使用 Kotlin 协程管理长时间运行的任务和其他可以异步运行的操作。