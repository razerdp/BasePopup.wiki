**Chinese** | [**English** ](https://github.com/razerdp/BasePopup/wiki/HOME_EN)
<p align="center"><img src="https://github.com/razerdp/BasePopup/blob/master/img/logo.png" alt="Logo图片似乎加载不出来" height="360"/></p>
<h3 align="center">BasePopup - Android下打造通用便捷的PopupWindow</h3>

### 简介

**BasePopup**库实质上是一个抽象类，内封**PopupWindow**和各种帮助方法。

旨在让开发者能够不再关注**PopupWindow**的各种奇葩问题和设置方法，转而关注于页面UI和动画交互。

**BasePopup**选择以抽象类来进行扩展，而没有使用适配器等设计模式，目的是为了让开发者能够得到最大化的控制权，而不是被限制在某个范围内，因此最终决定把库写成一个抽象类，在某种程度上来说，也可以看作为这只是一个工具类。

### Wiki导航

 - 如果您是首次接触BasePopup，请查看首页[**README**](https://github.com/razerdp/BasePopup)进行初步了解，并阅读工程提供的Demo以加深印象。
 - 如果您以前试用过BasePopup，请务必阅读[**重要版本变更**](https://github.com/razerdp/BasePopup/wiki/%E9%87%8D%E8%A6%81%E7%89%88%E6%9C%AC%E5%8F%98%E6%9B%B4)来了解一些破坏性的功能更新，如果符合里面的版本变更，这意味着您必须修正一些方法以免阻塞工程的正常Build。
 - 查阅更多的使用方法，请查看页面[**API**](https://github.com/razerdp/BasePopup/wiki/API)
 - 提交issue前请确保您的问题在wiki里查询过，并确认没有相同的问题后，依照issue模板进行提交，如果没有按照issue模板提交，该issue优先级降低，因为双方交流会耗时不少，效率相比按照issue模板提交的情况下低不少。
 - 本wiki使用例子如无特殊注明，均为[**基本使用**](https://github.com/razerdp/BasePopup/wiki/%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E6%99%AE%E9%80%9A%E4%BD%BF%E7%94%A8)中的DemoPopup。

### Download 

| **Release** | **Candy** |
| ---- | ---- |
| [![Download](https://api.bintray.com/packages/razerdp/maven/BasePopup/images/download.svg) ](https://bintray.com/razerdp/maven/BasePopup/_latestVersion) | [![Download](https://api.bintray.com/packages/razerdp/maven/BasePopup_Candy/images/download.svg) ](https://bintray.com/razerdp/maven/BasePopup_Candy/_latestVersion) |


<div align="center">
<table>
		<tr>
			<td rowspan="3" align="center">Compat组件</td>
			<td align="center"></td>
			<td align="center">support</td>
			<td align="center">lifecycle</td>
			<td align="center">androidx</td>
			<tr>
			<td align="center">Release</td>
			<td align="center">
				<a href = "https://bintray.com/razerdp/maven/BasePopup-compat-support/_latestVersion">
                	<img src="https://api.bintray.com/packages/razerdp/maven/BasePopup-compat-support/images/download.svg"/>		
                </a>
            </td>
			<td align="center">
				<a href = "https://bintray.com/razerdp/maven/BasePopup-compat-lifecycle/_latestVersion">
                	<img src="https://api.bintray.com/packages/razerdp/maven/BasePopup-compat-lifecycle/images/download.svg"/>		
                </a>
			</td>
			<td align="center">
				<a href = "https://bintray.com/razerdp/maven/BasePopup-compat-androidx/_latestVersion">
                	<img src="https://api.bintray.com/packages/razerdp/maven/BasePopup-compat-androidx/images/download.svg"/>		
                </a>
			</td>
			</tr>
			<tr>
			<td align="center">Candy</td>
			<td align="center">
				<a href = "https://bintray.com/razerdp/maven/BasePopup_Candy-compat-support/_latestVersion">
                	<img src="https://api.bintray.com/packages/razerdp/maven/BasePopup_Candy-compat-support/images/download.svg"/>		
                </a>
			</td>
			<td align="center">
				<a href = "https://bintray.com/razerdp/maven/BasePopup_Candy-compat-lifecycle/_latestVersion">
                	<img src="https://api.bintray.com/packages/razerdp/maven/BasePopup_Candy-compat-lifecycle/images/download.svg"/>		
                </a>
			</td>
			<td align="center">
				<a href = "https://bintray.com/razerdp/maven/BasePopup_Candy-compat-androidx/_latestVersion">
                	<img src="https://api.bintray.com/packages/razerdp/maven/BasePopup_Candy-compat-androidx/images/download.svg"/>		
                </a>
			</td>
		</tr>
			
</table>



</div>


添加依赖到Gradle（请把<b>{$latestVersion}</b>替换成上面的Jcenter标签所示版本）

```xml
	dependencies {

	        //BasePopup主体库
	        implementation 'com.github.razerdp:BasePopup:{$latestVersion}'

	        //BasePopup support支持库
	        implementation 'com.github.razerdp:BasePopup-compat-support:{$latestVersion}'

	        //BasePopup lifecycle支持库
	        implementation 'com.github.razerdp:BasePopup-compat-lifecycle:{$latestVersion}'

	        //BasePopup androidx支持库
	        implementation 'com.github.razerdp:BasePopup-compat-androidx:{$latestVersion}'
	        
	        //candy渠道
		//implementation 'com.github.razerdp:BasePopup_Candy:{$latestVersion}'
		//implementation 'com.github.razerdp:BasePopup_Candy-compat-support:{$latestVersion}'
		//implementation 'com.github.razerdp:BasePopup_Candy-compat-lifecycle:{$latestVersion}'
		//implementation 'com.github.razerdp:BasePopup_Candy-compat-androidx:{$latestVersion}'
	}
```

#### 问题Q&A

 - 除了查看issue以外，一些常见的QA或是BasePopup设计导致的一些疑惑会收集在Wiki中，具体请查看[**常见问题**](https://github.com/razerdp/BasePopup/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)


#### 感谢

 - 感谢FastBlur的作者开源的方法：[**源码**](https://github.com/paveldudka/blurring/blob/master/app/src/main/java/com/paveldudka/util/FastBlur.java)
 - 感谢[**@Guolei1130**](https://github.com/Guolei1130)的绕过Api限制的方法，文章地址：[**android_p_no_sdkapi_support**](https://github.com/Guolei1130/android_p_no_sdkapi_support)
 - 感谢您对我的支持，您的issue或是建议，是我持续更新的动力，愿我们可以共同进步-V-