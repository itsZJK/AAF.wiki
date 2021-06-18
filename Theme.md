# 我们依赖 Theme 的能力来让我们的 UI 组件达到可配置化的目的
* 不同的项目(或者说页面)对颜色、间距、字体大小等的要求都不相同
* 有一个统一配置的地方，并且能做到差异化
# 如何获取 Theme 中定义的资源
如果你想某一个 layout 布局的 background 等于 theme 中定义好的 colorPrimary，那你可以这样：
* 在 xml 中：
* `android:background="?attr/colorPrimary"`
* 布局中 ：
*  `backgroundColor = getColorFromTheme(R.attr.colorPrimary)`
_getColorFromTheme_ 是我们定义的 View/Context 的扩展方法，用于从 Theme 中读取对应的属性