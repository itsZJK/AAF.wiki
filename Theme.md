# 我们依赖 Theme 的能力来让我们的 UI 组件达到可配置化的目的
* 不同的项目(或者说页面)对颜色、间距、字体大小等的要求都不相同
* 有一个统一配置的地方，并且能做到差异化
# 用 theme 进行配置的一个例子
所有自定义组件的属性都在 attrs_widget.xml 中。
这里我用 OneSportsRoundButton 的配置来举个例子
1. 在 xml 中，你直接加上 `style="?attr/oneSportsRoundButtonStyle"` 那么它就会有一个默认的配置
> 这个配置指向我们在 thems 中定义的 `<item name="oneSportsRoundButtonStyle">@style/OneSports.RoundButton</item>`
2. 如果你想自定义一个特殊的配置，那么你可以参考上面的实现方式，参考 `oneSportsRoundButtonStyleStroke`
3. 使用代码 `OneSportsRoundButton(context.toTheme(R.style.Theme_Base), null, R.attr.oneSportsRoundButtonStyleStroke)`
> toTheme 是我们定义的 Context 的扩展方法，用于包装 ContextThemeWrapper

# 如何获取 Theme 中定义的资源
如果你想某一个 layout 布局的 background 等于 theme 中定义好的 colorPrimary，那你可以这样：
* 在 xml 中： `android:background="?attr/colorPrimary"`
* 布局中 ：`backgroundColor = getColorFromTheme(R.attr.colorPrimary)`
> _getColorFromTheme_ 是我们定义的 View/Context 的扩展方法，用于从 Theme 中读取对应的属性

# 你可能需要了解的一些知识点
[Android 样式系统 ](https://mp.weixin.qq.com/s/bPIXbaqr2-6Huyr_h8S62g)