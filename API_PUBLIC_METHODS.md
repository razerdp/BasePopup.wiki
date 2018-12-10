#### setPopupGravity(int popupGravity)

指定BasePopup的Gravity。
 - 不跟anchorView联系的情况下，gravity意味着在整个decorView中的方位
 - 如果跟anchorView联系，gravity意味着以anchorView为中心的方位
 
 >调用showPopupWindow()，此时BasePopup与anchorView无联系，则Gravity意味着BasePopup在整个decorView中的位置，类似于FrameLayout布局传入的Gravity。

 >调用showPopupWindow(View anchorView)，此时BasePopup与anchorView关联，则Gravity意味着BasePopup处于anchorView的位置，默认处于anchorView的正下方（左对齐）。
 
 **例子**
 
 当Gravity为`Gravity.TOP | Gravity.CENTER_HORIZONTAL`时，调用两种方法的差异。
 
 | **showPopupWindow()** | **showPopupWindow(View anchorView)** |
 | :---: | :---: |
 | <img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/gravity/showPopupWindow.gif"  height="360"/> | <img src="https://github.com/razerdp/Pics/blob/master/BasePopup/wiki/gravity/showPopupWindow(v).gif"  height="360"/> |
 | BasePopup显示在屏幕（DecorView）的上方并居中 | BasePopup显示在anchorView上方，并与anchorView居中对齐 |