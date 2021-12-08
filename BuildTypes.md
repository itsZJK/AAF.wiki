##   目前有三种 buildTypes ,包括 release、debug、internal
 > 每一种 buildTypes 都有对应的源码集，可以在 /lib/common/src 目录下查看。

 > 目前项目中对这三种 buildTypes 的定位是，release 用于生产环境，各项配置需谨慎修改；internal 用于内部测试配置，通常是指提交给测试同学使用的；debug 用于开发使用。

 > 关于项目中配置，可以参考 /lib/common/src 下 debug、release、internal 等文件的配置项
* 例如我们给 debug 和 internal 版本配置了全屏悬浮 view，但是 release 版本却没有
* 我们给每个 buildType 都配置了不同的 BaseUrl ,这样当你选择对应的构建版本的时候，会自动依赖对应的配置项

## buildType 主要配置的是构建相关的东西，比如 debug 类型可能需要打印日志，然后有自己对应的 BaseUrl; 但是 release 版本就需要关闭日志并配置签名文件等 
##  如果您要添加或更改某些设置（由于我们项目中统一了各个子 module 的 build.gradle 文件，因此要修改的话，请找到项目根目录的 buildLib.gradle 文件进行修改，这个变更会同步到所有的子 module）
### 以下代码示例创建了一个名为 internal 的 buildType ,并且为这个 buildType 指定了特殊的 versionNameSuffix 
```
  buildTypes {
    release {
      buildConfigField "boolean", "LOG_DEBUG", "false"
      minifyEnabled true
      proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
      versionNameSuffix = "-release"
    }
    create("internal") {
      versionNameSuffix = "-internal"
    }
  }
```

### 关于开发中如何切换 buildTypes
  ![Build Variants](https://api2.mubu.com/v3/document_image/5142ab83-99cf-409a-9d62-8dd0ef392fb7-1192228.jpg)
### 打包的时候可以直接使用命令行 gradlew assembleRelease 、gradlew assembleInternal 等命令；也可以打开 AndroidStudio 右侧的 Gradle 面板找到 app - Tasks - build ，然后找到对应的命令双击执行对应的 task

### 关于 buildType 的更多配置可以参考以下文档 [BuildType 的可配置项](https://developer.android.com/reference/tools/gradle-api/7.0/com/android/build/api/dsl/BuildType)，[如何配置 build 变体](https://developer.android.com/studio/build/build-variants)
  