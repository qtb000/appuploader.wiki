首先介绍下常用苹果iOS证书的常用类型

 

iOS Development:iOS开发证书（用于真机调试测试）

iOS Distribution:iOS发布证书（用于上架App Store）

 

APNs Development：iOS开发推送证书（配合iOS开发证书使用、用于开发真机测试推送通知）

Apple Push Services:iOS生产推送证书（配合iOS发布证书使用、用于上架后推送通知）

 

ios证书一般由p12和profiles文件组成，在开发工具打包的时候就会要求上传这两个文件！



 

一般申请iOS证书需要用到苹果电脑，在开发者中心网页申请，比较繁琐。

这里介绍使用Appuploader软件进行申请！

可以帮助在Windows电脑直接申请iOS证书，如果是使用HBuilder、AppCan、APICloud等工具跨平台开发，没有Mac的开发者，可以非常方便的申请iOS证书去打包苹果APP

[http://www.applicationloader.net/blog/zh/3361.html](http://www.applicationloader.net/blog/zh/3361.html)