### QuickPopupBuilder指引

QuickPopupBuilder是在BasePopup `2.0.1-alpha2`版本开始添加的一个用于快速构建一个PopupWindow的快速构建类。

QuickPopupBuilder存在的目的是为了解决简单的PopupWindow展示必须依赖BasePopup，导致了项目中存在过多的类的问题。

因QuickPopupBuilder主要是为了解决简单的PopupWindow展示问题，**因此如果您的Popup内含有大量复杂逻辑，请继承BasePopupWindow自行实现，QuickPopupBuilder无法解决复杂逻辑的问题。**

### 导航

 - [**特性**](#特性)
 - [**快速入门**](#快速入门)
   - [**最简使用方法**](#最简使用方法)
   - [**添加配置**](#添加配置)
   - [**点击事件**](#点击事件)
 - [**进阶**](#进阶)
   - [**点击事件进阶**](#点击事件进阶)
   - [**自定义QuickPopupConfig**](#自定义QuickPopupConfig)
   - [**config应用监听：OnConfigApplyListener**](#config应用监听：OnConfigApplyListener)

<br>
<br>

### 特性

 - QuickPopupBuilder支持链式调用，简单而强大
 - QuickPopupBuilder最终返回的皆是**QuickPopup**实例，您可以像普通BasePopup一样操作QuickPopup
 - QuickPopupBuilder与配置类QuickPopupConfig分离，高复用且扩展性高。

<br>
<br>

### 快速入门

#### 最简使用方法

使用QuickPopupBuilder将会是非常的简单，最简单的方法如下：

**在不配置文件的情况下，默认带有缩放弹出和消失动画**

**本指引将采取DemoPopup的布局**

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="@android:color/white"
    android:orientation="vertical"
    >

    <TextView
        android:id="@+id/tv_test"
        android:layout_width="150dp"
        android:layout_height="150dp"
        android:gravity="center"
        android:text="测试Demo"
        android:textColor="@color/color_black1"
        android:textSize="16sp"/>

</LinearLayout>
```

```java
        QuickPopupBuilder.with(getContext())
                .contentView(R.layout.popup_normal)
                .show();
```
<br>

**图示**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/quickpopup/simpleuse1.gif"  height="480"/>

<br>

***

<br>

#### 添加配置

如果您需要稍微复杂点的显示效果，可以尝试添加QuickPopupConfig来进行配置，QuickPopupConfig提供的方法跟您平时使用的BasePopup方法功能一致，具体可以查看[**WIKI#API**](https://github.com/razerdp/BasePopup/wiki/API)

```java
        QuickPopupBuilder.with(getContext())
                .contentView(R.layout.popup_normal)
                .config(new QuickPopupConfig()
                        .gravity(Gravity.TOP|Gravity.CENTER_HORIZONTAL)
                        .backgroundColor(Color.parseColor("#8fFEE697")))
                .show();
```

<br>

**图示**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/quickpopup/simpleuse2.gif"  height="480"/>

<br>

***

<br>

#### 点击事件

QuickPopupConfig允许您添加点击事件。

点击事件的方法有两个：

 - withClick(int viewId, View.OnClickListener listener)
 - withClick(int viewId, View.OnClickListener listener, boolean dismissWhenClick)

两个方法的区别在于第三个参数，第三个参数用于指定是否允许点击后dismiss这个Popup

```java
        QuickPopupBuilder.with(getContext())
                .contentView(R.layout.popup_normal)
                .config(new QuickPopupConfig()
                        .withClick(R.id.tv_test, new View.OnClickListener() {
                            @Override
                            public void onClick(View v) {
                                ToastUtils.ToastMessage(v.getContext(), "点击");
                            }
                        }))
                .show();
```
<br>

**图示**

| **withClick第三个参数为false** | **withClick第三个参数为true** |
| - | - |
| <p align="center"><img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/quickpopup/simpleuse3.gif" height="480"/></p> | <p align="center"><img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/quickpopup/simpleuse4.gif" height="480"/></p> |

<br>

***

<br>

#### 进阶

在`2.1.8-alpha2`之后的版本，针对QuickPopupBuilder进行了一些优化，因此进阶使用这里主要解释关于自定义Config的逻辑。

#### 点击事件进阶

在上面的描述中，点击事件我们用的是系统的OnClickListener，在`2.1.8-alpha2`之后，我们可以选择针对QuickPopup的clickWrapper，clickWrapper在回调中会抛出QuickPopup以供操作。

```java
        QuickPopupBuilder.with(getContext())
                .contentView(R.layout.popup_normal)
                .config(new QuickPopupConfig()
                        .withClick(R.id.tv_test, new OnQuickPopupClickListenerWrapper() {
                            @Override
                            public void onClick(QuickPopup basePopup, View v) {
                                ToastUtils.ToastMessage(basePopup.getContext(), basePopup.toString());
                            }
                        }, true))
                .show();
```


<br>

**图示**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/quickpopup/extra1.gif"  height="480"/>

<br>

***

<br>

#### 自定义QuickPopupConfig

自定义config允许您继承QuickPopupConfig并传递到QuickPopup，这在您需要自定义的时候非常有用。

```java
    public class TestConfig extends QuickPopupConfig {
        private String test = "tt";

        public String getTest() {
            return test;
        }
    }

    private void showPopup() {
        QuickPopup popup = QuickPopupBuilder.with(getContext())
                .contentView(R.layout.popup_normal)
                .config(new TestConfig())
                .show();
        ToastUtils.ToastMessage(getContext(),
                ((TestConfig) popup.getConfig()).getTest());
    }
```

<br>

**图示**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/quickpopup/extra2.gif"  height="480"/>

<br>

***

<br>

#### config应用监听：OnConfigApplyListener

在QuickPopup应用config配置的时候，QuickPopup允许您配置一个监听回调，您可以在回调中进行修改或获取。

在上述TestConfig的环境下，我们添加一个监听器：

```java
        QuickPopup popup = QuickPopupBuilder.with(getContext())
                .contentView(R.layout.popup_normal)
                .config(new TestConfig())
                .setOnConfigApplyListener(new QuickPopupBuilder.OnConfigApplyListener() {
                    @Override
                    public void onConfigApply(QuickPopup basePopup, QuickPopupConfig config) {
                        if (config instanceof TestConfig){
                            ((TestConfig) config).setTest("这是一个测试");
                        }
                    }
                })
                .show();
        ToastUtils.ToastMessage(getContext(),
                ((TestConfig) popup.getConfig()).getTest());
```

<br>

**图示**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/quickpopup/extra3.gif"  height="480"/>

<br>