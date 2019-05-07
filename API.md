<br>

><b>图片太小？不妨试试右键->新页面打开图片<b>

### Api

#### 公共方法（方法不按照字母排序，写到哪算到哪^_^）：

| **方法名** | **简述** |
| :- | :- |
| [**showPopupWindow**](#showPopupWindow)() | 弹出BasePopup，无参传入，此时不与anchorView关联。 |
| [**showPopupWindow**](#showpopupwindowview-anchorview)(View anchorView) | 弹出BasePopup，无参传入，此时跟传入的anchorView关联，默认弹出在anchorView下方，并尝试左侧对齐。 |
| [**showPopupWindow**](#showpopupwindowint-x-int-y)(int x, int y) | 在指定位置弹出Popup，此时不与anchorView关联。 |
| [**update**](#update)() | 啥都不干，单纯的update，简单的说，就是更新你所设置的所有东西。 |
| [**update**](#updateView-anchorView)(View anchorView) | 参考anchorView更新PopupWindow位置或大小等信息。 |
| [**update**](#updateint-x-int-y)(int x, int y) | 在指定位置更新PopupWindow位置或大小等信息。 |
| [**update**](#updatefloat-width-float-height)(float width, float height) | 更新PopupWindow的宽高 |
| [**update**](#updateint-x-int-y-float-width-float-height)(int x, int y, float width, float height) | 在指定位置更新PopupWindow位置或大小等信息。 |
| [**linkTo**](#linkToView-anchorView)(View anchorView) | 允许PopupWindow跟某个anchorView关联，其位置，可视性将会跟anchorView同步。 |
|  [**setPopupGravity**](#setpopupgravitygravitymode-mode-int-popupgravity)(GravityMode mode, int popupGravity)  | 指定BasePopup的Gravity。（带参考点模式） |
|  [**setPopupGravity**](#setpopupgravityint-popupgravity)(int popupGravity) | 指定BasePopup的Gravity。 |
|  [**setShowAnimation**](#setshowanimationanimation-showanimation)(Animation showAnimation) | 设置弹出BasePopup时的动画，该方法会覆盖[**onCreateShowAnimation**](#onCreateShowAnimation)返回的动画。 |
| [**setShowAnimator**](#setshowanimatoranimator-showanimator)(Animator showAnimator) | 设置弹出BasePopup时的属性动画，该方法会覆盖[**onCreateShowAnimator**](#onCreateShowAnimator)返回的动画。<li><b>如果时存在showAnimation和showAnimator，BasePopup会抛弃showAnimator，执行showAnimation。</b></li> |
| [**setDismissAnimation**](#setdismissanimationanimation-dismissanimation)(Animation dismissAnimation) | 设置退出BasePopup时的动画，该方法会覆盖[**onCreateDismissAnimation**](#onCreateDismissAnimation)返回的动画 |
| [**setDismissAnimator**](#setdismissanimatoranimator-dismissanimator)(Animator dismissAnimator) | 设置退出BasePopup时的属性动画，该方法会覆盖[**onCreateDismissAnimator**](#onCreateDismissAnimator)返回的动画。<li><b>如果时存在dismissAnimation和dismissAnimator，BasePopup会抛弃dismissAnimator，执行dismissAnimation。</b></li> |
| [**setBlurBackgroundEnable**](#setBlurBackgroundEnableboolean-blurBackgroundEnable)(boolean blurBackgroundEnable) | 设置是否允许BasePopup弹出时模糊背景。 |
| [**setBlurBackgroundEnable**](#setblurbackgroundenableboolean-blurbackgroundenable-onbluroptioninitlistener-optioninitlistener)(boolean blurBackgroundEnable, OnBlurOptionInitListener optionInitListener) | 设置是否允许BasePopup弹出时模糊背景，同时带有[**OnBlurOptionInitListener**](#OnBlurOptionInitListener) |
| [**setBlurOption**](#setbluroptionpopupbluroption-option)([**PopupBlurOption**](#PopupBlurOption) option) | 设置BasePopup的模糊配置，模糊配置请参考[**PopupBlurOption**](#PopupBlurOption) |
| [**setBackgroundColor**](#setbackgroundcolorint-color)(int color) | 设置BasePopup背景颜色，默认颜色 **#8f000000** 。 |
| [**setBackground**](#setbackgroundint-drawableids)(int drawableIds) | 设置BasePopup背景Drawable，传入resourceId。 |
| [**setBackground**](#setbackgrounddrawable-background)(Drawable background) | 设置BasePopup背景Drawable。 |
| [**setAutoShowInputMethod**](#setautoshowinputmethodedittext-edittext-boolean-autoshow)(EditText editText, boolean autoShow) | 设置BasePopup在弹出时是否自动打开输入法。（当存在EditText） |
| [**setSoftInputMode**](#setsoftinputmodeint-softinputmode)(int softInputMode) | 设置输入法适配flag。 |
| [**setAdjustInputMethod**](#setadjustinputmethodboolean-needadjust)(boolean needAdjust) | 设置BasePopup是否自适应输入法，当输入法弹出时自动让出区域以保证显示完整。 |
| [**setAdjustInputMethod**](#setadjustinputmethodboolean-needadjust-int-flag)(boolean needAdjust, int flag) | 设置BasePopup是否自适应输入法，当输入法弹出时自动让出区域以保证显示完整，同时传入softInputMode。 |
| [**setAlignBackground**](#setAlignBackgroundboolean-isAlignBackground)(boolean isAlignBackground) | 设置BasePopup的背景是否对齐到ContentView所处位置，默认情况下背景铺满整个屏幕。<li>**该方法仅对背景颜色层有效，对模糊层无效。**</li> |
| [**setAlignBackgroundGravity**](#setAlignBackgroundGravityint-gravity)(int gravity) | 设置PopupWindow的背景对齐PopupWindow的方式，请传入**Gravity**中的值。<li>**该方法仅对背景颜色层有效，对模糊层无效。**</li> |
| [**~~setAllowDismissWhenTouchOutside~~**](#setAllowDismissWhenTouchOutsideboolean-dismissWhenTouchOutside)(boolean dismissWhenTouchOutside) | **已废弃，请使用[**setOutSideDismiss**](#setOutSideDismissboolean-outSideDismiss)** |
| [**setOutSideDismiss**](#setOutSideDismissboolean-outSideDismiss)(boolean outSideDismiss) | 设置是否允许点击BasePopup**外部**时触发dismiss。<br>**【注】：此处外部指contentView外。** |
| [**~~setAllowInterceptTouchEvent~~**](#setAllowInterceptTouchEventboolean-touchable)(boolean touchable) | **(已废弃，请使用[**setOutSideTouchable**](#setOutSideTouchableboolean-touchable))** |
| [**setOutSideTouchable**](#setOutSideTouchableboolean-touchable)(boolean touchable) | 是否允许BasePopup外部响应事件 <br>**【注】：此处外部指contentView外。** |
| [**setBackPressEnable**](#setBackPressEnableboolean-backPressEnable)(boolean backPressEnable) | 设置BasePopup是否允许返回键dismiss，默认允许。 |
| [**setAutoLocatePopup**](#setAutoLocatePopupboolean-isAutoLocatePopup)(boolean isAutoLocatePopup) | 设置是否允许自动适配BasePopup位置。<br>当传值为true时，BasePopup的适配逻辑如下：**如果当前屏幕不足以完整显示您的BasePopup，则BasePopup会自行移位到其镜像位置。** |
| [**setClipChildren**](#setClipChildrenboolean-clipChildren)(boolean clipChildren) | 设置BasePopup是否裁剪contentView，默认为true，该方法常与动画配置有关。<li>传入true，contentView则会被裁剪至其绘制边界内，动画如放大动画会受到影响而无法突破其绘制范围。</li><li>传入false，contentView允许突破绘制范围。</li> |
| [**setClipToScreen**](#setClipToScreenboolean-clipToScreen)(boolean clipToScreen) | 设置BasePopup是否禁止布局到屏幕外，默认为true。<br><li>如果传入true，当contentView宽高大于屏幕宽高，在允许范围内会自动进行位移以满足限制条件，这可能会导致[**setAutoLocatePopup**](#setautolocatepopupboolean-isautolocatepopup)失效</li> |
| [**setEventInterceptor**](#setEventInterceptorPopupWindowEventInterceptor-eventInterceptor)([PopupWindowEventInterceptor](#PopupWindowEventInterceptor)<P> eventInterceptor) | 添加BasePopup事件拦截器，该方法允许传入一个[PopupWindowEventInterceptor](#PopupWindowEventInterceptor)对BasePopup的内部事件进行拦截，提供用户自定义执行的操作，如计算偏移、提前测量、控制show方法等。  |
| [**setOffsetX**](#setOffsetXint-offsetX)(int offsetX) | 设置BasePopup的x方向上的偏移量。 |
| [**setOffsetY**](#setOffsetYint-offsetY)(int offsetY) | 设置BasePopup的y方向上的偏移量。 |
| [**setPopupAnimationStyle**](#setPopupAnimationStyleint-animationStyleRes)(int animationStyleRes) | 设置PopupWindow的动画style，跟普通PopupWindow使用方法一致。<br>**不推荐使用这个方法，转由库的动画方法实现** |
| [**setPopupFadeEnable**](#setPopupFadeEnableboolean-isPopupFadeAnimate)(boolean isPopupFadeAnimate) | 设置BasePopup是否淡入淡出。 |
| [**setPopupWindowFullScreen**](#setPopupWindowFullScreenboolean-isFullScreen)(boolean isFullScreen) | 设置BasePopup是否全屏显示（覆盖状态栏），默认为true。 |
| [**setOnDismissListener**](#setondismisslistenerondismisslistener-ondismisslistener)([**OnDismissListener**](#OnDismissListener) onDismissListener) | 设置dismiss监听。 |
| [**setOnBeforeShowCallback**](#setonbeforeshowcallbackonbeforeshowcallback-monbeforeshowcallback)([**OnBeforeShowCallback**](#OnBeforeShowCallback) mOnBeforeShowCallback) | 设置BasePopup弹出前的回调。 |
| [**setMinWidth**](#setMinWidthint-minWidth)(int minWidth) | 设置BasePopup最小宽度。 |
| [**setMinHeight**](#setMinHeightint-minHeight)(int minHeight) | 设置BasePopup最小高度。 |
| [**setMaxWidth**](#setMaxWidthint-maxWidth)(int maxWidth) | 设置BasePopup最大宽度。 |
| [**setMaxHeight**](#setMaxHeightint-maxHeight)(int maxHeight) | 设置BasePopup最大高度。 |

#### 其他

| **类 or 方法名** | **简述** |
| :- | :- |
| [**PopupWindowEventInterceptor**](#PopupWindowEventInterceptor) | 允许用户通过[**setEventInterceptor**](#setEventInterceptorPopupWindowEventInterceptor-eventInterceptor)来配置一个BasePopup内部适配的拦截器，通过拦截器进行自定义适配 |
| [**PopupBlurOption**](#PopupBlurOption) | 针对BasePopup的模糊配置类，允许用户配置BasePopup的各种模糊属性。 |
| [**QuickPopupBuilder**](#QuickPopupBuilder) | 提供链式调用生成简单的BasePopup，避免生成过多BasePopup类。 |
| [**QuickPopupConfig**](#QuickPopupConfig) | 提供[**QuickPopupBuilder**](#QuickPopupBuilder)使用的配置类，配置**QuickPopup**的各类参数。 |
| **onCreateShowAnimation** | 该方法决定您的PopupWindow将会以怎样的动画展示出来，返回**null**则不执行动画。 |
| **onCreateShowAnimator** | 该方法决定您的PopupWindow将会以怎样的属性动画展示出来，返回**null**则不执行动画。 |
| **onCreateDismissAnimation** | 该方法决定您的PopupWindow将会以怎样的动画消失，返回**null**则不执行动画。 |
| **onCreateDismissAnimator** | 该方法决定您的PopupWindow将会以怎样的属性动画消失，返回**null**则不执行动画。 |
| **onAnchorTop** | 在anchorView上方显示回调，[**setAutoLocatePopup**](#setAutoLocatePopupboolean-isAutoLocatePopup)为true时适用。 |
| **onAnchorBottom** | 在anchorView下方显示回调，[**setAutoLocatePopup**](#setAutoLocatePopupboolean-isAutoLocatePopup)为true时适用。 |
| **getPopupWindow** | 获取PopupWindow实例。 |

<br>

***
***

<br>


### showPopupWindow()

弹出BasePopup，无参传入，此时不与anchorView关联。

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/showpopup/showPopupWindow.gif"  height="480"/>

<br>

***

<br>

### showPopupWindow(View anchorView)

弹出BasePopup，无参传入，此时跟传入的anchorView关联，默认弹出在anchorView下方，并尝试左侧对齐。

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/showpopup/showPopupWindow(v).gif"  height="480"/>

<br>

***

<br>

### showPopupWindow(int x, int y)

在指定位置弹出Popup，此时不与anchorView关联。

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/anypos/anypos.gif"  height="480"/>

<br>

***

<br>

### update()

啥都不干，单纯的update，简单的说，就是更新你所设置的所有东西。

 - **WARN：非常不建议在连续update的情况下使用背景模糊，这会导致较大的性能消耗。**

**Demo：**

**See also** 

>[**update**](#updateView-anchorView)

<br>

***

<br>

### update(View anchorView)

参考anchorView更新PopupWindow位置或大小等信息。

 - 该方法跟anchorView关联，即您的gravity，offset等会跟随anchorView变化而变化
 - **WARN：非常不建议在连续update的情况下使用背景模糊，这会导致较大的性能消耗。**

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/update/update.gif"  height="480"/>

<br>

***

<br>

### update(int x, int y)

在指定位置更新PopupWindow位置或大小等信息。

 - **WARN：非常不建议在连续update的情况下使用背景模糊，这会导致较大的性能消耗。**

**Demo：**

**See also** 

>[**update**](#updateView-anchorView)

<br>

***

<br>

### update(float width, float height)

更新PopupWindow的宽高

 - **WARN：非常不建议在连续update的情况下使用背景模糊，这会导致较大的性能消耗。**

**Demo：**

**See also** 

>[**update**](#updateView-anchorView)

<br>

***

<br>

### update(int x, int y, float width, float height)

在指定位置更新PopupWindow位置或大小等信息。

 - **WARN：非常不建议在连续update的情况下使用背景模糊，这会导致较大的性能消耗。**

**Demo：**

**See also** 

>[**update**](#updateView-anchorView)

<br>

***

<br>

### linkTo(View anchorView)

允许PopupWindow跟某个anchorView关联，其位置，可视性将会跟anchorView同步。

 - **WARN：非常不建议在anchorView频繁变化的情况下使用背景模糊，这会导致较大的性能消耗。**

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/linkto/linkto.gif"  height="480"/>

<br>

***

<br>

### setPopupGravity(int popupGravity)

指定BasePopup的Gravity。
 - 不跟anchorView关联的情况下，gravity意味着在整个decorView中的方位
 - 如果跟anchorView关联，gravity意味着以anchorView为中心的方位
 
 >调用showPopupWindow()，此时BasePopup与anchorView无关联，则Gravity意味着BasePopup在整个decorView中的位置，类似于FrameLayout布局传入的Gravity。

 >调用showPopupWindow(View anchorView)，此时BasePopup与anchorView关联，则Gravity意味着BasePopup处于anchorView的位置，默认处于anchorView的正下方（左对齐）。
 
**Demo：**
 
 当Gravity为`Gravity.TOP | Gravity.CENTER_HORIZONTAL`时，调用两种方法的差异。
 
 | **showPopupWindow()** | **showPopupWindow(View anchorView)** |
 | :---: | :---: |
 | <img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/gravity/showPopupWindow.gif"  height="480"/> | <img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/gravity/showPopupWindow(v).gif"  height="480"/> |
 | BasePopup显示在屏幕（DecorView）的上方并居中 | BasePopup显示在anchorView上方，并与anchorView居中对齐 |

<br>

***

<br>

### setPopupGravity(GravityMode mode, int popupGravity)

带模式指定BasePopup的Gravity。
 - 不跟anchorView关联的情况下，gravity意味着在整个decorView中的方位
 - 如果跟anchorView关联
   - GravityMode = ALIGN_TO_ANCHOR_SIDE，此时gravity意味着以anchorView的边为参考点，BasePopup将尝试对齐anchorView的边。
   - GravityMode = RELATIVE_TO_ANCHOR，此时gravity意味着以anchorView整体为参考点，BasePopup将尝试定位到anchorView的某个方位。

**Demo**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/gravity/gravity_mode.gif"  height="480"/>

<br>

***

<br>

### setShowAnimation(Animation showAnimation)

设置弹出BasePopup时的动画，该方法会覆盖[**onCreateShowAnimation**](#onCreateShowAnimation)返回的动画。

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/animate/showAnimation.gif"  height="480"/> 

<br>

***

<br>

### setShowAnimator(Animator showAnimator)

设置弹出BasePopup时的属性动画，该方法会覆盖[**onCreateShowAnimator**](#onCreateShowAnimator)返回的动画。<li><b>如果时存在showAnimation和showAnimator，BasePopup会抛弃showAnimator，执行showAnimation。</b></li>

<br>

**Demo：**

**See also** 

>[**setShowAnimation**](#setshowanimationanimation-showanimation)

<br>

***

<br>

### setDismissAnimation(Animation dismissAnimation)

设置退出BasePopup时的动画，该方法会覆盖[**onCreateDismissAnimation**](#onCreateDismissAnimation)返回的动画。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/animate/dismissAnimation.gif"  height="480"/> 

<br>

***

<br>

### setDismissAnimator(Animator dismissAnimator)

设置退出BasePopup时的属性动画，该方法会覆盖[**onCreateDismissAnimator**](#onCreateDismissAnimator)返回的动画。<li><b>如果时存在dismissAnimation和dismissAnimator，BasePopup会抛弃dismissAnimator，执行dismissAnimation。</b></li>

<br>

**Demo：**

**See also**

>[**setDismissAnimation**](#setDismissAnimationanimation-dismissAnimation)

<br>

***

<br>

### setBlurBackgroundEnable(boolean blurBackgroundEnable)

设置是否允许BasePopup弹出时模糊背景。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/blur/blurBackground.gif"  height="480"/> 

<br>

***

<br>

### setBlurBackgroundEnable(boolean blurBackgroundEnable, OnBlurOptionInitListener optionInitListener)

设置是否允许BasePopup弹出时模糊背景，同时带有OnBlurOptionInitListener

<br>

**Demo：**

**See also** 

>[**setBlurBackgroundEnable**](#setBlurBackgroundEnableboolean-blurBackgroundEnable)

<br>

***

<br>

### setBlurOption(PopupBlurOption option)

设置BasePopup的模糊配置，模糊配置请参考[**PopupBlurOption**](#PopupBlurOption)

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/blur/blurView.gif"  height="480"/> 

<br>

***

<br>

### setBackgroundColor(int color)

设置BasePopup背景颜色，默认颜色 **#8f000000** 。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/background/color.gif"  height="480"/> 

<br>

***

<br>

### setBackground(int drawableIds)

设置BasePopup背景Drawable，传入resourceId，**如果传值为0，则无背景**

**Demo：**

**See also** 

>[**setBackground**](#setBackgrounddrawable-background)

<br>

***

<br>

### setBackground(Drawable background)

设置BasePopup背景Drawable。
 
 - 背景Drawable的ScaleType固定为**ScaleType.MATRIX**，目前没开放相关API以供修改。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/background/drawable.gif"  height="480"/> 

<br>

***

<br>

### setAutoShowInputMethod(EditText editText, boolean autoShow)

设置BasePopup在弹出时是否自动打开输入法（如果存在EditText）。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/input/autoshow.gif"  height="480"/> 

<br>

***

<br>

### setSoftInputMode(int softInputMode)

设置输入法适配flag，目前仅针对**WindowManager.LayoutParams.SOFT_INPUT_ADJUST_PAN**和**WindowManager.LayoutParams.SOFT_INPUT_ADJUST_RESIZE**适配，其余情况暂不适配。

<br>

**Demo：**

**See also**

>[**setAdjustInputMethod**](#setAdjustInputMethodboolean-needAdjust-int-flag)

<br>

***

<br>

### setAdjustInputMethod(boolean needAdjust)

设置BasePopup是否自适应输入法，当输入法弹出时自动让出区域以保证显示完整

 - 传值为true，则默认ADJUST_RESIZE
 - 传值为false，则默认ADJUST_NOTHING

<br>

**See also**

>[**setAdjustInputMethod**](#setAdjustInputMethodboolean-needAdjust-int-flag)

<br>

***

<br>

### setAdjustInputMethod(boolean needAdjust, int flag)

设置BasePopup是否自适应输入法，当输入法弹出时自动让出区域以保证显示完整，同时传入softInputMode。

 - flag取值请查看`android.view.WindowManager.LayoutParams#softInputMode`
 - 目前仅针对**WindowManager.LayoutParams.SOFT_INPUT_ADJUST_PAN**和**WindowManager.LayoutParams.SOFT_INPUT_ADJUST_RESIZE**适配，其余情况暂不适配。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/input/adjust.gif"  height="480"/> 

<br>

***

<br>

### setAlignBackground(boolean isAlignBackground)

设置BasePopup的背景是否对齐到ContentView所处位置，默认情况下背景铺满整个屏幕。(通常用于Popup上方不需要背景下方需要的场景，一般跟anchorView关联)

 - 该方法仅对背景颜色层有效，对模糊层无效。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/align/alignbg.gif"  height="480"/> 

<br>

***

<br>

### setAlignBackgroundGravity(int gravity)

设置PopupWindow的背景对齐PopupWindow的方式，请传入 **Gravity** 中的值
  
  - 该方法必须结合`setAlignBackgound()`使用才能生效
  - 传入**Gravity.NO_GRAVITY**则意味着不对齐
  - 该方法仅对背景颜色层有效，对模糊层无效。
  - **注意本方法与[**setPopupGravity**](#setpopupgravityint-popupgravity)所表示的Gravity意义不一样，[**setPopupGravity**](#setpopupgravityint-popupgravity)指的是相对于目标的方位，而本方法则是对齐的边，比如Bottom，指的是蒙层的底边与contentView的底边对齐，就跟RelativeLayout的align一样，从方法名就区分开来了。**

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/align/alignbg_plus.gif" height="480"/>

<br>

***

<br>

### ~~setAllowDismissWhenTouchOutside(boolean dismissWhenTouchOutside)~~

已废弃，请使用[**setOutSideDismiss**](#setOutSideDismissboolean-outSideDismiss)

<br>

***

<br>

### setOutSideDismiss(boolean outSideDismiss)

设置是否允许点击BasePopup外部时触发dismiss

 - 【注】：此处外部指contentView外。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/dismissoutside/dismissoutside.gif"  height="480"/> 

<br>

***

<br>

### ~~setAllowInterceptTouchEvent(boolean touchable)~~

已废弃，请使用[**setOutSideTouchable**](#setOutSideTouchableboolean-touchable)

<br>

***

<br>

### setOutSideTouchable(boolean touchable)

设置是否允许BasePopup外部响应事件，默认拦截。

 - ~~【注】：如果响应事件，则背景层将会被去除（如果存在背景层又可以点击外部，这在交互和逻辑上是冲突的），去除背景层自2.1.0版本开始生效。~~
 - 【注】：2.1.8-beta6开始，继续支持背景和模糊，黑科技换了个实现方案~DecorView无敌！

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/touchintercept/touchintercept.gif"  height="480"/> 

<br>

***

<br>

### setBackPressEnable(boolean backPressEnable)

设置BasePopup是否允许返回键dismiss，默认允许。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/backpressenable/backpress.gif"  height="480"/> 

<br>

***

<br>

### setAutoLocatePopup(boolean isAutoLocatePopup)

设置是否允许自动适配BasePopup位置。

 - 当传值为true时，BasePopup的适配逻辑如下：

  - 如果当前屏幕不足以完整显示您的BasePopup，则BasePopup会自行移位到其镜像位置。

>例如：某个BasePopup显示在某个View的下方，而屏幕下方位置不足以完整的显示BasePopup，则BasePopup会显示在View的上方。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/autolocated/autolocated.gif"  height="480"/> 

<br>

***

<br>

### setClipChildren(boolean clipChildren)

设置BasePopup是否裁剪contentView，默认为true，该方法常与动画配置有关。

 - 传入true，contentView则会被裁剪至其绘制边界内，动画如放大动画会受到影响而无法突破其绘制范围。
 - 传入false，contentView允许突破绘制范围。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/clipchildren/clipchildren.gif"  height="480"/> 

<br>

***

<br>

### setClipToScreen(boolean clipToScreen)

设置BasePopup是否禁止布局到屏幕外，默认为true。

 - 如果传入true，当contentView宽高大于屏幕宽高，在允许范围内会自动进行位移以满足限制条件，这可能会导致[setAutoLocatePopup](#setautolocatepopupboolean-isautolocatepopup)失效

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/clipscreen/clipscreen.gif"  height="480"/> 

<br>

***

<br>

### setEventInterceptor(PopupWindowEventInterceptor eventInterceptor)

添加BasePopup事件拦截器，该方法允许传入一个PopupWindowEventInterceptor对BasePopup的内部事件进行拦截，提供用户自定义执行的操作，如计算偏移、提前测量、控制show方法等。

<br>

***

<br>

### setOffsetX(int offsetX)

设置BasePopup的x方向上的偏移量。

<br>

**Demo：**

<img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/offset/offset.gif"  height="480"/> 

<br>

***

<br>

### setOffsetY(int offsetY)

设置BasePopup的y方向上的偏移量。

<br>

**See also**

>[**setOffsetX**](#setOffsetXint-offsetX)

<br>

***

<br>

### setPopupAnimationStyle(int animationStyleRes)

设置PopupWindow的动画style，跟普通PopupWindow使用方法一致。**不推荐使用这个方法，转由库的动画方法实现**

<br>

***

<br>

### setPopupFadeEnable(boolean isPopupFadeAnimate)

设置BasePopup是否淡入淡出，实际上就是[**setPopupAnimationStyle**](#setPopupAnimationStyleint-animationStyleRes)的实现。

<br>

***

<br>

### setPopupWindowFullScreen(boolean isFullScreen)

设置BasePopup是否全屏显示（覆盖状态栏），默认为**true**。

<br>

***

<br>

### setOnDismissListener(OnDismissListener onDismissListener)

设置dismiss监听。

<br>

***

<br>

### setOnBeforeShowCallback(OnBeforeShowCallback mOnBeforeShowCallback)

设置BasePopup弹出前的回调。

<br>

***

<br>

### setMinWidth(int minWidth)

设置BasePopup最小宽度

<br>

***

<br>

### setMinHeight(int minHeight)

设置BasePopup最小高度

<br>

***

<br>

### setMaxWidth(int maxWidth)

设置BasePopup最大宽度

<br>

***

<br>

### setMaxHeight(int maxHeight)

设置BasePopup最大高度

<br>

***
***

<br>
<br>

### PopupWindowEventInterceptor

允许用户通过[**setEventInterceptor**](#setEventInterceptorPopupWindowEventInterceptor-eventInterceptor)来配置一个BasePopup内部适配的拦截器，通过拦截器进行自定义适配，其中拦截器方法包括：

  - onPreMeasurePopupView：允许用户拦截BasePopup预测量过程
    - `basePopupWindow`：BasePopupWindow对象
    - `contentView`：contentView
    - `width`：BasePopup默认预测量contentView的宽度
    - `height`：BasePopup默认预测量contentView的高度

  - onTryToShowPopup：允许用户拦截BasePopup的show过程
    - `basePopupWindow`：BasePopupWindow对象
    - `popupWindow`：BasePopup内部**PopupWindow**对象
    - `anchorView`：关联的锚点View
    - `gravity`：[**gravity**](#setpopupgravityint-popupgravity)
    - `offsetX`：用户设置的水平偏移量
    - `offsetY`：用户设置的垂直偏移量

  - onCalculateOffset：允许用户拦截BasePopup默认的偏移计算过程
    - `basePopupWindow`：BasePopupWindow对象
    - `anchorView`：关联的锚点View
    - `offsetX`：用户设置的水平偏移量
    - `offsetY`：用户设置的垂直偏移量

  - onCalculateOffsetResult：提供BasePopup偏移量计算结果回调，允许用户在回调中做弹出前最后一次修正
    - `basePopupWindow`：BasePopupWindow对象
    - `anchorView`：关联的锚点View
    - `offsetResult`：BasePopup默认计算的偏移量
    - `offsetX`：用户设置的水平偏移量
    - `offsetY`：用户设置的垂直偏移量

  - onKeyboardChangeResult：提供BasePopup针对键盘适配的偏移计算结果回调，允许用户在该回调中做偏移修正
    - `keyboardHeight`：键盘高度
    - `isKeyBoardVisible`：键盘是否弹出
    - `offsetResult`：BasePopup默认计算contentView移动到完全可见状态的偏移量

<br>

***

<br>

### PopupBlurOption

针对BasePopup的模糊配置类，允许用户配置BasePopup的各种模糊属性。

| 方法名 | 作用 |
| :-- | :-- |
| **setBlurView** | 设置BasePopup弹出时背景模糊的View，**传入为空则无模糊效果** |
| **setBlurRadius** | 设置BasePopup弹出时背景模糊的程度，`默认值为6`，**传值限定在0~25之间** |
| **setBlurPreScaleRatio** | 设置BasePopup弹出时背景模糊前的缩放比值，`默认值为0.6`，越接近1则缩放越小，模糊则越接近原图。 |
| **setBlurInDuration** | 设置BasePopup弹出时背景模糊淡入时间，`默认500` |
| **setBlurOutDuration** | 设置BasePopup在dismiss时背景模糊淡出时间，`默认500` |
| **setBlurAsync** | 是否子线程模糊，`默认true` |
| **setFullScreen** | 是否全背景模糊，`默认true`，如果**setBlurView传值为空，该方法无效**，建议参考[**setBlurBackgroundEnable**](#setblurbackgroundenableboolean-blurbackgroundenable)使用 |

<br>

***

<br>

### QuickPopupBuilder

>关于QuickPopupBuilder的详细指引，请查看[**QuickPopupBuilder指引**](https://github.com/razerdp/BasePopup/wiki/QuickPopupBuilder)

提供链式调用生成简单的BasePopup，避免生成过多BasePopup类。

| 方法名 | 作用 |
| :-- | :-- |
| **with** | 创建一个QuickPopupBuilder |
| **contentView** | 设置一个contentView，**传入layoutid** |
| **width** | 设置BasePopup宽度，`默认WRAP_CONTENT` |
| **height** | 设置BasePopup高度，`默认WRAP_CONTENT` |
| **~~wrapContentMode~~** | **已废弃**，~~使用包裹模式，即宽高都为WRAP_CONTENT~~ |
| **config** | 配置config，详见[**QuickPopupConfig**](#QuickPopupConfig) |
| **build** | 返回该Builder构建的QuickPopup |
| **show** | 返回该Builder构建的QuickPopup，并执行[**showPopupWindow**](#showPopupWindow)方法 |
| **show(View)** | 返回该Builder构建的QuickPopup，并执行[**showPopupWindow(View)**](#showpopupwindowview-anchorview)方法 |


实例代码：
```
        QuickPopupBuilder.with(getContext())
                .contentView(R.layout.popup_normal)
                .config(new QuickPopupConfig()
                        .gravity(Gravity.RIGHT | Gravity.CENTER_VERTICAL)
                        .withClick(R.id.tx_1, new View.OnClickListener() {
                            @Override
                            public void onClick(View v) {
                                Toast.makeText(getContext(), "clicked", Toast.LENGTH_LONG).show();
                            }
                        }))
                .show();
```

<br>

***

<br>

### QuickPopupConfig

>关于QuickPopupBuilder的详细指引，请查看[**QuickPopupBuilder指引**](https://github.com/razerdp/BasePopup/wiki/QuickPopupBuilder)

提供[**QuickPopupBuilder**](#QuickPopupBuilder)使用的配置类，配置QuickPopup的各类参数。

| 方法名 | 作用 |
| :-- | :-- |
| **generateDefault** | 构建默认的QuickPopupConfig |
| **withShowAnimation** | **@see also** [**setShowAnimation**](#setshowanimationanimation-showanimation) |
| **withDismissAnimation** | **@see also** [**setDismissAnimation**](#setdismissanimationanimation-dismissanimation) |
| **withShowAnimator** | **@see also** [**setShowAnimator**](#setshowanimatoranimator-showanimator) |
| **withDismissAnimator** | **@see also** [**setDismissAnimator**](#setdismissanimatoranimator-dismissanimator) |
| **dismissListener** | **@see also** [**setOnDismissListener**](#setondismisslistenerondismisslistener-ondismisslistener) |
| **blurBackground** | **@see also** [**setBlurBackgroundEnable**](#setBlurBackgroundEnableboolean-blurBackgroundEnable) |
| **blurBackground** | **@see also** [**setBlurBackgroundEnable**](#setblurbackgroundenableboolean-blurbackgroundenable-onbluroptioninitlistener-optioninitlistener) |
| **withBlurOption** | **@see also** [**setBlurOption**](#setbluroptionpopupbluroption-option) |
| **withClick** | 设置点击事件，传入contentView响应点击事件的View id |
| **withClick(int , onclicklistener , boolean)** | 设置点击事件，传入contentView响应点击事件的View id，点击是否dismiss |
| **fadeInAndOut** | **@see also** [**setPopupFadeEnable**](#setPopupFadeEnableboolean-isPopupFadeAnimate) |
| **offsetX** | **@see also** [**setOffsetX**](#setOffsetXint-offsetX) |
| **offsetY** | **@see also** [**setOffsetY**](#setoffsetyint-offsety) |
| **alignBackground** | **@see also** [**setAlignBackground**](#setalignbackgroundboolean-isalignbackground) |
| **autoLocated** | **@see also** [**setAutoLocatePopup**](#setautolocatepopupboolean-isautolocatepopup) |
| **background** | **@see also** [**setBackground**](#setbackgrounddrawable-background) |
| **backgroundColor** | **@see also** [**setBackgroundColor**](#setbackgroundcolorint-color) |
| **gravity** | **@see also** [**setPopupGravity**](#setpopupgravityint-popupgravity) |
| **clipChildren** | **@see also** [**setClipChildren**](#setclipchildrenboolean-clipchildren) |
| **allowInterceptTouchEvent** | **@see also** [**setAllowInterceptTouchEvent**](#setallowintercepttoucheventboolean-touchable) |
| **allowInterceptTouchEvent** | **@see also** [**setAllowInterceptTouchEvent**](#setallowintercepttoucheventboolean-touchable) |