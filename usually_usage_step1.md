# 基本使用方法

正如[README](https://github.com/razerdp/BasePopup/blob/master/README.md)所写，定制您的`BasePopup`，至少需要三步：

 - 定制您的xml布局
 - 创建class并继承`BasePopupWindow`，然后编写内部代码逻辑
 - new出对象并调用其`showPopupWindow()`或其重载方法

建议：在需要多次弹窗的场景下，PopupWindow应作为成员变量使用，并且在使用时进行延迟初始化对象，以减少内存使用以及对象复用，增加效率。

~~建议2：因为`PopupWindow`需要获取`windowToken`，所以在activity没有完全展示出来时（即执行到onResume()），有可能获取不到windowToken导致`PopupWindow`无法弹窗，通常情况下是在`onCreate()`中创建弹窗并执行弹出操作无效，此时建议您用`handler.postDelayed()`方法来进行弹窗，后续考虑将该方法封装到库里面。~~（**该方法自1.8.6开始已经添加，现在在`onCreate()`也可以直接showPopupWindow了**）

## Step 1：定制您的xml布局

通常情况下，您的弹窗都是包含着两层（大小通常采取match_parent）：
 - 位于底层的mask蒙层（填充整个手机屏幕）
 - 浮动在mask上的内容层（包裹内容）

因此，您的布局也应按照对应层次来编写:

```xml
<!--根布局，一般用作蒙层-->
<RelativeLayout
        android:id="@+id/popup_mask"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@color/popup_bg"//蒙层颜色，自定，推荐 #8f000000
        >
		
		
	<!--动画布局，一般用作内容填充和动画展示-->
        <LinearLayout
            android:id="@+id/popup_content"
            android:layout_width="match_parent"
            android:layout_height="wrap_content" //浮动内容布局一般高度为wrap_content
            android:orientation="vertical"
            android:layout_centerInParent="true"
            android:background="@android:color/white"
            >
			
           <!--内容控件，自行填充需要的View-->

        </LinearLayout>
</RelativeLayout>
```

图例：

![布局图例](https://github.com/razerdp/BasePopup/blob/master/img/TIM%E6%88%AA%E5%9B%BE20170920164421.png)

xml参考示例：[一般弹窗示例布局](https://github.com/razerdp/BasePopup/blob/master/app/src/main/res/layout/popup_dialog.xml)

### 特殊情况

某些情况下，您可能有需要写出非填充整个屏幕的`PopupWindow`，比如下面这种情况：

![非全屏型popup](https://github.com/razerdp/BasePopup/blob/master/img/comment_popup.gif)

此时我们留意到该`PopupWindow`并不包含蒙层，因此我们不需要根布局填充屏幕，示例：

```xml
<RelativeLayout
        android:id="@+id/popup_mask"
        android:layout_width="wrap_content" //宽度改为wrap_content
        android:layout_height="wrap_content"//高度改为wrap_content
        android:background="@color/popup_bg"//蒙层颜色，自定，推荐 #8f000000
        >
		
		
	<!--动画布局，一般用作内容填充和动画展示-->
        <LinearLayout
            android:id="@+id/popup_content"
            android:layout_width="match_parent"
            android:layout_height="wrap_content" //浮动内容布局一般高度为wrap_content
            android:orientation="vertical"
            android:layout_centerInParent="true"
            android:background="@android:color/white"
            >
			
           <!--内容控件，自行填充需要的View-->

        </LinearLayout>
</RelativeLayout>
```

针对这种情况，您可以把根布局设置为`wrap_content`，在构造器中也指定为**ViewGroup.LayoutParams.WRAP_CONTENT**，示例：

```java
 public WrapContentPopup(Context context, int w, int h) {
        super(context, w, h);
    }

 //使用时：
 new WrapContentPopup(context,ViewGroup.LayoutParams.WRAP_CONTENT,ViewGroup.LayoutParams.WRAP_CONTENT).showPopupWindow();
```

为了保持简洁，建议重载但参数传入的构造器，示例：

```java
 public WrapContentPopup(Activity context) {
        super(context, ViewGroup.LayoutParams.WRAP_CONTENT, ViewGroup.LayoutParams.WRAP_CONTENT);
    }

 //使用时：
 new WrapContentPopup(context).showPopupWindow();
```

[特殊型弹窗示例布局](https://github.com/razerdp/BasePopup/blob/master/app/src/main/res/layout/popup_comment.xml)