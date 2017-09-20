### 引用：
**添加Jitpack到您的root gradle，如果无法导包，一般情况下都是这个原因，请仔细检查**

```xml
	allprojects {
		repositories {
			...
			maven { url "https://jitpack.io" }
		}
	}
```


**添加依赖（请把最新版替换成jitpack标签所示版本）**

[![](https://jitpack.io/v/razerdp/BasePopup.svg)](https://jitpack.io/#razerdp/BasePopup)

```xml
	dependencies {
	        compile 'com.github.razerdp:BasePopup:最新版'
	}
```

如果无法导包，请按照下面两个方法检查并尝试：
 - 翻墙
 - 确认将Jitpack添加到到您的项目gradle脚本里面（即第一步）

---

### 基本使用方法

正如[README](https://github.com/razerdp/BasePopup/blob/master/README.md)所说，使用BasePopup，您需要至少三步（具体的文档和用例将会在后面的文档中完成）：

 - 定制您的xml布局
 - 创建class并继承BasePopupWindow，然后编写内部代码逻辑
 - new出对象并调用其showPopupWindow()或重载方法

建议：在需要多次弹窗的场景下，PopupWindow应作为成员变量使用，并且在使用时进行延迟初始化对象，以减少内存使用以及对象复用，增加效率。

建议2：因为PopupWindow需要获取windowToken，所以在activity没有完全展示出来时（即执行到onResume()），有可能获取不到windowToken导致PopupWindow无法弹窗，通常情况下是在`onCreate()`中创建弹窗并执行弹出操作无效，此时建议您用`handler.postDelayed()`方法来进行弹窗，后续考虑将该方法封装到库里面。