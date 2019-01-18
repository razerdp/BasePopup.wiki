### QuickPopupBuilder指引

QuickPopupBuilder是在BasePopup `2.0.1-alpha2`版本开始添加的一个用于快速构建一个PopupWindow的快速构建类。

QuickPopupBuilder存在的目的是为了解决简单的PopupWindow展示必须依赖BasePopup，导致了项目中存在过多的类的问题。

因QuickPopupBuilder主要是为了解决简单的PopupWindow展示问题，**因此如果您的Popup内含有大量复杂逻辑，请继承BasePopupWindow自行实现，QuickPopupBuilder无法解决复杂逻辑的问题。**

### 导航

 - [**特性*](#特性)
 - [**快速入门**](#快速入门)
 - [**进阶**](#进阶)

<br>
<br>

### 特性

 - QuickPopupBuilder支持链式调用，简单而强大
 - QuickPopupBuilder最终返回的皆是**QuickPopup**实例，您可以像普通BasePopup一样操作QuickPopup
 - QuickPopupBuilder与配置类QuickPopupConfig分离，高复用且扩展性高。

