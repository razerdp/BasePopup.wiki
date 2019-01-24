[**Chinese**](https://github.com/razerdp/BasePopup/wiki/%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95) | **English**

<b>Examples of this wiki use DemoPopup in [**Common Useage**](#Common-Useage). <b>

### Basic Usage

- [Configuration](#Configuration)
     - [Blur Configuration](#Blur-Configuration)
- [Common Usage](#Common-Usage)
     - [1.Create your popup xml file](#1Create-your-popup-xml-file)
     - [2.Create popup class which extends BasePopupWindow](#2Create-popup-class-which-extends-BasePopupWindow)
     - [3.Complete abstract method](#3Complete-abstract-method)
     - [4.show！](#4show)
- [QuickPopupBuilder chained usage](#QuickPopupBuilder-chained-usage)
     - [Sample](#Sample)
	 
	 
### Configuration

#### Blur Configuration

**Support blur background from 1.9.0-alpha（Just call：`setBlurBackgroundEnable(boolean)`）**

**RenderScript minimum support api 17 (lower case will use fastblur),you need to configure the following code in gradle**

```xml
defaultConfig {
        renderscriptTargetApi 25
        renderscriptSupportModeEnabled true
    }
```

<br>

### Common Usage

#### 1.Create your popup xml file

Customize your PopupWindow layout just like you would normally customize a View layout.

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_gravity="center"
    android:background="@android:color/holo_blue_dark"
    android:orientation="vertical"
    >

    <TextView
        android:id="@+id/tx_1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:padding="16dp"
        android:text="test1"
        android:textColor="@color/color_black1"/>

</LinearLayout>
```
<p align="left"><img src="https://github.com/razerdp/Pics/blob/master/BasePopup/%E7%BC%96%E5%86%99xml.png" height="360"/></p>



#### 2.Create popup class which extends BasePopupWindow

```java
public class DemoPopup extends BasePopupWindow {
    public DemoPopup(Context context) {
        super(context);
    }

    @Override
    public View onCreateContentView() {
        return null;
    }
}
```


#### 3.Complete abstract method

**It is strongly recommended to use `createPopupById()` in `onCreateContentView()` to inflate view so that the library can correctly parse and adapt.**

```java
public class DemoPopup extends BasePopupWindow {
    public DemoPopup(Context context) {
        super(context);
    }

    // Must be implemented, return your contentView here
    // recommended to use createPopupById() for inflate
    @Override
    public View onCreateContentView() {
        return createPopupById(R.layout.popup_normal);
    }

    // The following are optional codes (not required)
    // Return to the show and dismiss animations for PopupWindow. Basepopup provides several default animations, which can be freely implemented here.
    @Override
    protected Animation onCreateShowAnimation() {
        return getDefaultScaleAnimation(true);
    }

    @Override
    protected Animation onCreateDismissAnimation() {
        return getDefaultScaleAnimation(false);
    }
}
```


#### 4.show！

There are three ways to show PopupWindow:`showPopupWindow()`,`showPopupWindow(View anchor)` and `showPopupWindow(int x, int y)`：


```java
new DemoPopup(getContext()).showPopupWindow();
//new DemoPopup(getContext()).showPopupWindow(v);
//new DemoPopup(getContext()).showPopupWindow(x,y);
```
<br>

These three methods have different meanings:

 - `showPopupWindow()`：No-params method，At this point, the PopupWindow reference object is the screen (or the entire DecorView).Gravity behaves just like the Gravity in FrameLayout, indicating which position it is on the screen.
 - `showPopupWindow(View anchor)`：Set an anchorView.At this point, the PopupWindow reference object is the incoming anchorView.The performance of Gravity means that this PopupWindow should be in the orientation of the target AnchorView.
 - `showPopupWindow(int x, int y)`：Set the position for basepopup,At this point PopupWindow will pop up at the specified location.

>Suggestion：If PopupWindow needs to repeat the display or retain state, it is recommended to be used as a member variable instead of being created as a local variable each time.

>For more apis on Gravity, check out：[Wiki-Api：Gravity](https://github.com/razerdp/BasePopup/wiki/API#setpopupgravityint-popupgravity)

Sample for `showPopupWindow()`：

 - `showPopupWindow()`

| **gravity = CENTER<br>In the above example<br>xml specifies layout_gravity=center** | **gravity = RIGHT \| CENTER_VERTICAL** |
| - | - |
| <p align="center"><img src="https://github.com/razerdp/Pics/blob/master/BasePopup/show_1.gif" height="360"/></p> | <p align="center"><img src="https://github.com/razerdp/Pics/blob/master/BasePopup/show_2.gif" height="360"/></p> |

 - `showPopupWindow(View v)`

| **gravity = CENTER<br>In the above example<br>xml specifies layout_gravity=center** | **gravity = RIGHT \| CENTER_VERTICAL** |
| - | - |
| <p align="center"><img src="https://github.com/razerdp/Pics/blob/master/BasePopup/show_3.gif" height="360"/></p> | <p align="center"><img src="https://github.com/razerdp/Pics/blob/master/BasePopup/show_4.gif" height="360"/></p> |


 - `showPopupWindow(int x, int y)`

 | **gravity = CENTER<br>In the above example<br>xml specifies layout_gravity=center** |
 | - |
 | <p align="center"><img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/anypos/anypos.gif" height="360"/></p> |

<br>

---

### Advanced usage

**Note: The example layout used for advanced use is consistent with the [ScalePopup.java](https://github.com/razerdp/BasePopup/blob/master/app/src/main/java/razerdp/demo/popup/ ScalePopup.java) layout in Demo.**

 - [Delayed initialization](#Delayed-initialization)
 - [Animation](#Animation)
   - [Pop-up animation](#Pop-up-animation)
   - [Dismiss animation](#Dismiss-animation)
 - [Blur](#Blur)
   - [Blur background](#Blur-background)
   - [Partial blur](#Partial-blur)
 - [Callbacks](#Callbacks)
   - [Callback before popup](#Callback-before-popup)
   - [Callback before dismiss](#Callback-before-dismiss)


### Delayed initialization

某些情况下，您可能需要在构造方法中传入某些数据（例如[**#115**](https://github.com/razerdp/BasePopup/issues/115)），在BasePopup初始化之前进行传值或操作，这时候您可以在构造方法中指定是否延迟初始化。

延迟初始化需要您做两件事：

 - 构造器传入`delayInit`为true
 - 在合适的时候调用`delayInit()`方法进行初始化

例如：

```java
   public DemoPopup(Context context) {
        //最后一个参数指定延迟初始化，默认false，即不延迟
        super(context,true);
        //do something
        delayInit();
    }
```

**请务必调用delayInit()方法通知BasePopup进行初始化，否则可能会导致意料之外的效果**
   

### Animation

在BasePopup中，您可以很轻松的定制您的进场动画或者退场动画，而不需要跟普通PopupWindow那样写好xml然后再设置进来。

在BasePopup中，我们提供了以下四个方法供您设置：

 - [onCreateShowAnimation()](#onCreateShowAnimation) - 显示时执行的补间动画
 - [onCreateShowAnimator()](#onCreateShowAnimator) - 显示时执行的属性动画
 - [onCreateDismissAnimation()](#onCreateDismissAnimation) - 退出时执行的补间动画
 - [onCreateDismissAnimator()](#onCreateDismissAnimator) - 退出时执行的属性动画
 
以上四个方法默认目标是`onCreateContentView()`所返回的contentView，一般情况下，用户的contentView即代表整个PopupWindow。不过也有例外的情况，比如contentView里面有多个子控件，有时候我们仅仅希望某个子控件执行动画，此时我们可以通过`onCreateAnimateView()`来指定执行动画的View，默认返回null，即取contentView。

**注：上述四个方法可以同时实现，当同种类型方法同时返回Animation和Animator时，BasePopup优先执行Animation，抛弃Animator**

<br>

#### Pop-up animation

#### onCreateShowAnimation

 - 返回一个Animation，在BasePopup显示的时候执行，返回为空则不执行动画。
   - 如果同时覆写了`onCreateShowAnimator()`并不返回空，则忽略`onCreateShowAnimator()`的返回
   
```java
public class DemoPopup extends BasePopupWindow {
    public DemoPopup(Context context) {
        super(context);
    }

    @Override
    public View onCreateContentView() {
        return createPopupById(R.layout.popup_normal);
    }

    @Override
    protected Animation onCreateShowAnimation() {
        Animation showAnimation = new ScaleAnimation(0, 1f, 0, 1f);
        showAnimation.setDuration(500);
        return showAnimation;
    }
}
```
<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_onCreateShowAnimation.gif"  height="480"/>

#### onCreateShowAnimator

 - 返回一个Animator，在BasePopup显示的时候执行，返回为空则不执行动画。
   - 如果同时覆写了`onCreateShowAnimation()`并不返回空，则忽略本方法的返回

```java
public class DemoPopup extends BasePopupWindow {
    public DemoPopup(Context context) {
        super(context);
        //不裁剪contentView
        setClipChildren(false);
    }

    @Override
    public View onCreateContentView() {
        return createPopupById(R.layout.popup_normal);
    }

    @Override
    protected Animator onCreateShowAnimator() {
        ObjectAnimator showAnimator = ObjectAnimator.ofFloat(getDisplayAnimateView(), View.TRANSLATION_Y, getHeight() * 0.75f, 0);
        showAnimator.setDuration(1000);
        showAnimator.setInterpolator(new OvershootInterpolator(6));
        return showAnimator;
    }
}
```
<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_onCreateShowAnimator.gif"  height="480"/>

<br>

#### Dismiss animation

#### onCreateDismissAnimation

 - 返回一个Animation，在BasePopup退出的时候执行，返回为空则不执行动画。
   - 如果同时覆写了`onCreateDismissAnimator()`并不返回空，则忽略`onCreateDismissAnimator()`的返回
   
```java
public class DemoPopup extends BasePopupWindow {
    public DemoPopup(Context context) {
        super(context);
    }

    @Override
    public View onCreateContentView() {
        return createPopupById(R.layout.popup_normal);
    }


    @Override
    protected Animation onCreateDismissAnimation() {
        Animation showAnimation = new ScaleAnimation(1f, 0, 1f, 0);
        showAnimation.setDuration(500);
        return showAnimation;
    }
}
```
<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_onCreateDismissAnimation.gif"  height="480"/>

#### onCreateDismissAnimator

 - 返回一个Animator，在BasePopup退出的时候执行，返回为空则不执行动画。
   - 如果同时覆写了`onCreateDismissAnimation()`并不返回空，则忽略本方法的返回
   
```java
public class DemoPopup extends BasePopupWindow {
    public DemoPopup(Context context) {
        super(context);
        //不裁剪contentView
        setClipChildren(false);
    }

    @Override
    public View onCreateContentView() {
        return createPopupById(R.layout.popup_normal);
    }

    @Override
    public void showPopupWindow() {
        getDisplayAnimateView().setTranslationY(0);
        super.showPopupWindow();
    }

    @Override
    protected Animator onCreateDismissAnimator() {
        ObjectAnimator showAnimator = ObjectAnimator.ofFloat(getDisplayAnimateView(), View.TRANSLATION_Y, 0, getHeight() * 0.75f);
        showAnimator.setDuration(1000);
        showAnimator.setInterpolator(new OvershootInterpolator(-6));
        return showAnimator;
    }
}
```

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_onCreateDismissAnimator.gif"  height="480"/>

<br>
<br>


***

>Ex:如果把onCreateShowAnimator和onCreateDismissAnimator的例子结合，会有一个意想不到的效果哦~

```java
public class DemoPopup extends BasePopupWindow {
    public DemoPopup(Context context) {
        super(context);
        //不裁剪contentView
        setClipChildren(false);
    }

    @Override
    public View onCreateContentView() {
        return createPopupById(R.layout.popup_normal);
    }

    @Override
    protected Animator onCreateShowAnimator() {
        return createAnimator(true);
    }

    @Override
    protected Animator onCreateDismissAnimator() {
        return createAnimator(false);
    }

    private Animator createAnimator(boolean isShow) {
        ObjectAnimator showAnimator = ObjectAnimator.ofFloat(getDisplayAnimateView(),
                View.TRANSLATION_Y,
                isShow ? getHeight() * 0.75f : 0,
                isShow ? 0 : getHeight() * 0.75f);
        showAnimator.setDuration(1000);
        showAnimator.setInterpolator(new OvershootInterpolator(isShow ? 6 : -6));
        return showAnimator;

    }
}
```
<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_animation_ex.gif"  height="480"/>

<br>
<br>

### Blur

BasePopup支持模糊，可以模糊真个背景也可以模糊某个具体的View。

如果您需要模糊功能，请先按照基本使用中的[模糊配置](#模糊配置)进行gradle的配置。

#### Blur background

模糊背景仅仅需要您调用一个方法：`setBlurBackgroundEnable(boolean)`，传入true，即可开启背景模糊。

以上面Ex的DemoPopup为例：

```java
        DemoPopup mDemoPopup = new DemoPopup(getContext());
        mDemoPopup.setBlurBackgroundEnable(true);
```
<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_blur_full.gif"  height="480"/>

#### Blur background configuration

如果您需要对背景模糊进行定制，例如时间、模糊程度等修改，我们还提供了`setBlurBackgroundEnable(boolean blur, OnBlurOptionInitListener optionInitListener)`方法，该方法要求传入一个callback，在执行模糊前还可以进行一次修正。

```java
        DemoPopup mDemoPopup = new DemoPopup(getContext());
        mDemoPopup.setBlurBackgroundEnable(true, new BasePopupWindow.OnBlurOptionInitListener() {
            @Override
            public void onCreateBlurOption(PopupBlurOption option) {
				//设置模糊渐入时间
                option.setBlurInDuration(1000);
				//设置模糊程度（0<radius<25）
                option.setBlurRadius(15);
            }
        });
```
<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_blur_full_with_option.gif"  height="480"/>

<br>

#### Partial blur

通过**PopupBlurOption**，您除了可以定制您的模糊参数外，还可以指定某个View模糊。

```java
        DemoPopup mDemoPopup = new DemoPopup(getContext());
        mDemoPopup.setBlurOption(new PopupBlurOption()
                  .setBlurView(findViewById(R.id.btn_test)));
```
示例图中“请模糊我”的按钮即代码中id为btn_test的View。

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_blur_view.gif"  height="480"/>

<br>

### Callbacks

除了常规的`onDismissListener()`，BasePopup还提供了展示前和dismiss前的回调，供您确认或修改PopupWindow，并决定PopupWindow能否继续进行show/dismiss。

#### Callback before popup

 - **BasePopupWindow.OnBeforeShowCallback()**，该回调在调用了showPopupWindow()或showPopupWindow(view)后，在真正显示前进行回调，根据返回值决定是否可以继续执行下去。
   - 返回值为true，则继续执行
   - 返回值为false，则阻断执行
 
```java
        DemoPopup mDemoPopup = new DemoPopup(getContext());
        mDemoPopup.setOnBeforeShowCallback(new BasePopupWindow.OnBeforeShowCallback() {
            int count;

            @Override
            public boolean onBeforeShow(View contentView, View anchorView, boolean hasShowAnimate) {
                count++;
                Toast.makeText(getContext(), String.valueOf(count), Toast.LENGTH_SHORT).show();
                return count % 2 == 0;
            }
        });
```

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_callback_show.gif"  height="480"/>

#### Callback before dismiss

 - **BasePopupWindow.OnDismissListener()**，该回调在调用了dismiss()后，在真正退出前进行回调，根据返回值决定是否可以继续执行下去。
   - 默认不强制要求实现**onBeforeDismiss()**，如果您有需要可以进行override
   - 返回值为true，则继续执行
   - 返回值为false，则阻断执行
   
```java
        DemoPopup mDemoPopup = new DemoPopup(getContext());
        mDemoPopup.setOnDismissListener(new BasePopupWindow.OnDismissListener() {
            int count;

            @Override
            public boolean onBeforeDismiss() {
                count++;
                Toast.makeText(getContext(), String.valueOf(count), Toast.LENGTH_SHORT).show();
                return count % 2 == 0;
            }

            @Override
            public void onDismiss() {

            }
        });
```

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki_callback_dismiss.gif"  height="480"/>
