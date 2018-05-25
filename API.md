Api列表
---

**预览图太小的话可以右键新页面打开图片看大图。**

**预览图太小的话可以右键新页面打开图片看大图。**

**预览图太小的话可以右键新页面打开图片看大图。**

---

### `setPopupFadeEnable(boolean)`
 * 决定您的PopupWindow是否淡入淡出（针对整个PopupWindow）

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/3mMgjak.png) | ![](https://i.imgur.com/8n3s5ej.gif) |
| ![](https://i.imgur.com/JRdlTVI.png) | ![](https://i.imgur.com/EIb4XLi.gif) |

### `setAutoShowInputMethod(EditText, boolean)`
 * PopupWindow在展示的时候自动打开输入法，在传入参数时请务必传入**EditText**

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/idFYRXm.png) | ![](https://i.imgur.com/x5kCzpZ.gif) |
| ![](https://i.imgur.com/xnvivk3.png) | ![](https://i.imgur.com/AhURC6E.gif) |

### `setAdjustInputMethod(boolean)`
 * PopupWindow是否需要自适应输入法，为输入法弹出让出区域

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/BIYEQxG.png) | ![](https://i.imgur.com/7UBYZy0.gif) |
| ![](https://i.imgur.com/j3FrUg4.png) | ![](https://i.imgur.com/gUhJnjM.gif) |

### `setBackPressEnable(boolean)`
 *  是否允许PopupWindow返回键dismiss

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/dLHPP2w.png) | ![](https://i.imgur.com/dSZGJ8G.gif) |
| ![](https://i.imgur.com/C9NkfR4.png) | ![](https://i.imgur.com/WgZQzy2.gif) |

### `setPopupWindowFullScreen(boolean)`
 *  是否允许PopupWindow覆盖屏幕（包含状态栏）
 * 本方法将会导致输入法屏幕适配失效[setAdjustInputMethod(boolean, int)](https://github.com/razerdp/BasePopup/wiki/API#setadjustinputmethodboolean)，具体表现为无法根据输入法自动腾出位置，因为Window.Flag=Full_Screen时，layout管理交由Window而非Activity，两者冲突暂时无解决方案。

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/CdKVGbE.png) | ![](https://i.imgur.com/0OnhRhE.gif) |
| ![](https://i.imgur.com/ZN1sU7o.png) | ![](https://i.imgur.com/njsPAWT.gif) |

### `setPopupBackgroundColor(int)`
 *  设置PopupWindow背景颜色，默认颜色为**#8f000000**

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/X4u4EI7.png) | ![](https://i.imgur.com/dZVU4xG.gif) |

### `setBlurBackgroundEnable(boolean)`
 *  设置PopupWindow弹出时是否模糊背景。

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/nnsBbSq.png) | ![](https://i.imgur.com/ag1k8Ji.gif) |
| ![](https://i.imgur.com/LPFnrEC.png) | ![](https://i.imgur.com/EGVwTEq.gif) |

### `setBlurBackgroundEnable(boolean, OnBlurOptionInitListener)` and `setBlurOption(PopupBlurOption)`
 *  应用模糊配置，提供`OnBlurOptionInitListener`进行设置
 *  关于OptionBlur请查看[OptionBlur wiki]()

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/2hHYmUJ.png) | ![](https://i.imgur.com/8l2EbTB.gif) |

### `setOnBeforeShowCallback(OnBeforeShowCallback)`
 *  设置PopupWindow显示前的回调。
   * 返回false即阻止弹窗
   * 返回true允许弹窗

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/QipP2L8.png) | ![](https://i.imgur.com/4Yr1HVv.gif) |

### `setOffsetX(int)`/`setOffsetY(int)`
 *  设定x,y位置的偏移量(中心点在popup的左上角)
 * **一般跟showPopupWindow(View)**方法挂钩，在调用`showPopupWindow(View)`后，默认表现跟`ShowAsDropDown`一致，在anchorView的下方且跟锚点对齐
 * 对于`Match_Parent`全屏PopupWindow无效

| 代码 | 预览 |
| ---- | ---- |
| ![](https://i.imgur.com/56Ou9nd.png) | ![](https://i.imgur.com/i1AGGT2.gif) |
| ![](https://i.imgur.com/rcBaLyL.png) | ![](https://i.imgur.com/PzC0axe.gif) |
