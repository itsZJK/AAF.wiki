# 如何使用协程解决业务开发过程中的实际问题
> 下面的代码示例都和本项目中的实际编码相关，例如 Flow、HttpResult 、Repository、LiveData 等等这些，示例代码都和日常调用高度相似，以保证项代码的简单易读

> ### **下面给出的三种方式都有其对应的适用场景，**使用时务必结合当前业务需求使用不同的版本****

* 取消之前的任务
> 使用 cancelPreviousThenRun 来确保同一时间只有一个任务在进行

```
  val controlledRunner = ControlledRunner<Flow<HttpResult<Foo>>>()
  fun foo() = liveData {
    // 重点再这里
    controlledRunner.cancelPreviousThenRun {
      repository.getFoo()
    }.collect {
      emit(it)
    }
  }
```
* 让新任务排队等待
> 使用 afterPrevious 确保在新任务之前，先执行完已有的任务
```
val singleRunner = SingleRunner()
  fun foo() = liveData {
    // 让任务去排队等待依次执行
    singleRunner.afterPrevious {
      repository.getFoo()
    }.collect {
      emit(it)
    }
  }
```
* 复用前一个任务
> 直接复用之前的任务可以有效避免重复的网络请求(需仔细评估是否适用复用，如果是类似上面说的筛选其实是不适用复用的，它更适合取消前一个任务；但如果是根据 id 去查询数据，那就比较适用了)
```
val controlledRunner = ControlledRunner<Flow<HttpResult<Foo>>>()
  fun foo() = liveData {
   // 它的行为和 「cancelPreviousThenRun 」相反，它会直接使用之前的请求而放弃新的请求
    controlledRunner.joinPreviousOrRun {
      repository.getFoo()
    }.collect {
      emit(it)
    }
  }
```
> 以上代码示例中所使用的方案来自这里，[代码](https://gist.github.com/objcode/7ab4e7b1df8acd88696cb0ccecad16f7#file-concurrencyhelpers-kt) [博客](https://medium.com/androiddevelopers/coroutines-on-android-part-iii-real-work-2ba8a2ec2f45)

> 事实上我们也可以通过自己手动取消协程的方式来达到类似的效果，但是需要自己做好[并发控制](https://kotlinlang.org/docs/shared-mutable-state-and-concurrency.html#thread-safe-data-structures)，而且上文给出了更好的实践
***




