[**Chinese**](https://github.com/razerdp/BasePopup/wiki) | **English** 
<p align="center"><img src="https://github.com/razerdp/BasePopup/blob/master/img/logo.png" alt="Logo图片似乎加载不出来" height="360"/></p>
<h3 align="center">BasePopup - A powerful and convenient PopupWindow library for Android</h3>

### Introduction

The **BasePopup** library is an abstract class that contains **PopupWindow** and various methods.

Designed to allow developers to stop paying attention to **PopupWindow** various troublesome adaptation issues and setup methods, instead focusing on page UI and animation interaction.

**BasePopup** chooses to extend with abstract classes without using design patterns such as adapters, because developers are given maximum control, rather than being limited to a certain scope, so the final decision is to design the library into an abstract class. To some extent, can also be seen as just a tool class.

### Wiki guide

 - If you are new to BasePopup, check out the home page [**README**](https://github.com/razerdp/BasePopup) for a preliminary look and read the Demo provided by the project to deepen your impression.
 - If you have tried BasePopup before, be sure to read [**Important Version Changes**](https://github.com/razerdp/BasePopup/wiki/%E9%87%8D%E8%A6%81%E7%89 %88%E6%9C%AC%E5%8F%98%E6%9B%B4) to understand some destructive feature updates, if it meets the version changes inside, this means you must correct some methods to avoid blocking the normal works. 
 - For more usage, please see the page [**API**](https://github.com/razerdp/BasePopup/wiki/API)
 - Before submitting an issue, please make sure that your question has been queried in the wiki, and after confirming that there is no identical problem, submit it according to the issue template. If you do not follow the issue template, the issue priority will be reduced because the communication will take a lot of time and efficiency. It is much lower than the case of submitting according to the issue template.
 - Examples of this wiki use are [**Basic Use**](https://github.com/razerdp/BasePopup/wiki/%E4%BD%BF%E7%94%A8%E6%) DemoPopup in 96% B9%E6%B3%95#%E6%99%AE%E9%80%9A%E4%BD%BF%E7%94%A8).

### Download 

| **Release** | **Candy** |
| ---- | ---- |
| [![Download](https://api.bintray.com/packages/razerdp/maven/BasePopup/images/download.svg) ](https://bintray.com/razerdp/maven/BasePopup/_latestVersion) | [![Download](https://api.bintray.com/packages/razerdp/maven/BasePopup_Candy/images/download.svg) ](https://bintray.com/razerdp/maven/BasePopup_Candy/_latestVersion) |


Add dependencies to Gradle (Please replace <b>{$latestVersion}</b> with the version shown in the Jcenter tab above)

```xml
	dependencies {
	        implementation 'com.github.razerdp:BasePopup:{$latestVersion}'
	        
	        //candy version
	        //implementation 'com.github.razerdp:BasePopup_Candy:{$latestVersion}'
	}
```

#### Q&A

 - In addition to viewing issues, some common QA or BasePopup design considerations will be collected in the wiki, please see [**Frequently Asked Questions**](https://github.com/razerdp/BasePopup/wiki/%E5 %B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)


#### Thanks

 - Thanks to the open source method of the author of FastBlur: [** source code**] https://github.com/paveldudka/blurring/blob/master/app/src/main/java/com/paveldudka/util/FastBlur.java)
 - Thanks to [**@Guolei1130**](https://github.com/Guolei1130) for bypassing the Api limit. The article address: [**android_p_no_sdkapi_support**](https://github.com/Guolei1130/android_p_no_sdkapi_support )
 - Thank you for your support, your issue or suggestion is my continuous update, I hope we can progress together :)