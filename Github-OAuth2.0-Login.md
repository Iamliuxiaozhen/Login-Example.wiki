# 文章概述
这篇文章告诉你如何接入Github的OAuth2.0登录，并赋予接入教程。属于非Github官方的接入Github-OAuth2.0文档。
> [!TIP]
>本教程正在更新中，尚未完成。
# 官方文档
官方文档（中文版本）：[https://docs.github.com/zh/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps](https://docs.github.com/zh/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps)
官方文档（英文版本）：[https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps)
# 接入
## 创建Github OAuth 应用
>[!warning]
>请注意，Github官方建议考虑创建的是Github APP，而非Github OAuth。本教程仍然教给你使用OAuth接入的方式。至于Github APP接入的方式看后续。

> [!TIP]
>特别提示，在组织下创建Github-OAuth2.0 APP的页面可能与在个人页面创建Github OAuth2.0的页面不太一样。（至少显示方式是不一样的）

导航到以下页面（英文）
```
Settings->Developer Settings->OAuth APPs
```
如果您开启了翻译或中文插件，请导航到以下路径：
```
设置->开发者设置->OAuth应用
```

如果您看不会上面的路径及导航，请展开下面的内容，查看如何进入这个页面。
<details>
<summary>英文路径导航</summary>
访问您的<a href="https://github.com">Github</a>首页。登录后请点击您的头像。并点击「Settings」您会被导航到这里，如下图：
<img src="images/Github-Oauth2.0-Login/1.png">
<hr>
此时，我们点击最下面的按钮，就是「Developer Settings」点击进入。您可以看到这个页面，如下图所示。
<img src="images/Github-OAuth2.0-Login/2.png">
<hr>
我们点击左侧的「OAuth APPs」进入
好了，我给你导航到了。
</details>
<details>
  <summary>中文路径导航</summary>
  访问您的<a href="https://github.com">Github</a>首页。登录后请点击您的头像。并点击「设置」您会被导航到这里，如下图：
<img src="images/Github-Oauth2.0-Login/3.png">
<hr>
此时，我们点击最下面的按钮，就是「开发者设置」点击进入。您可以看到这个页面，如下图所示。
<img src="images/Github-OAuth2.0-Login/4.png">
<hr>
我们点击左侧的「OAuth APPs」进入
好了，我给你导航到了。
</details>
