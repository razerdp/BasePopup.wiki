### Api

#### 方法（方法不排序进行，写到哪算到哪^_^）：

| **返回值<br>（缺省则返回BasePopupWindow）** | **方法** |
| :- | :- |
|  / | [**setPopupGravity**](#setPopupGravity)(int popupGravity)<br><br>指定BasePopup的Gravity。<br> <ul><li>不跟anchorView联系的情况下，gravity意味着在整个decorView中的方位</li><li>如果跟anchorView联系，gravity意味着以anchorView为中心的方位</li></ul> |
|  / | [**setShowAnimation**](#setShowAnimation)(Animation showAnimation)<br><br>设置显示BasePopup时的动画，该方法会覆盖[**onCreateShowAnimation**](#onCreateShowAnimation)返回的动画。 |
| / | [**setShowAnimator**](#setShowAnimator)(Animator showAnimator)<br><br>设置显示BasePopup时的属性动画，该方法会覆盖[**onCreateShowAnimator**](#onCreateShowAnimator)返回的动画。<li><b>如果时存在showAnimation和showAnimator，BasePopup会抛弃showAnimator，执行showAnimation。</b></li> |
| / | [**setDismissAnimation**](#setDismissAnimation)(Animation dismissAnimation)<br><br>设置退出BasePopup时的动画，该方法会覆盖[**onCreateDismissAnimation**](#onCreateDismissAnimation)返回的动画 |