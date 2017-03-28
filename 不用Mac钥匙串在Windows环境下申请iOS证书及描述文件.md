我们在开发iOS应用中，要用到各样的证书，在开发者中心创建这些证书比较麻烦，最气的是开发者中心的访问速度时快时慢，经常为了创建一个证书花费大量时间，下面介绍迅速创建iOS各类证书及描述文件的方法。

这里用到一个工具Appuploader，可以在Windows、Linux和Mac系统中运行。

一、创建发布证书

1.打开软件，使用开发者账号登录
![](https://static.oschina.net/uploads/space/2017/0323/164038_xoJA_3284589.png)

2.选择证书创建模块
![](https://static.oschina.net/uploads/space/2017/0323/164104_V9p8_3284589.png)

3.以创建发布证书为例，选择第三项，其它可以创建开发证书等，根据需要选择。
![](https://static.oschina.net/uploads/space/2017/0323/164126_NG7C_3284589.png)

4.输入名称，邮箱，证书密码，点击ok创建。
![](https://static.oschina.net/uploads/space/2017/0323/164140_hxUg_3284589.png)
5.创建成功了下载保存p12文件
![](https://static.oschina.net/uploads/space/2017/0323/164156_bsLj_3284589.png)

二、创建描述文件

1.选择创建描述文件模块
![](https://static.oschina.net/uploads/space/2017/0323/164212_AJrZ_3284589.png)

2.选择第三项发布描述文件，可以创建其它描述文件根据需要选择
![](https://static.oschina.net/uploads/space/2017/0323/164230_uCmG_3284589.png)

3.选择在开发者中心创建的APP IDs，勾选关联之前创建的发布证书，输入名字，点击ok创建
![](https://static.oschina.net/uploads/space/2017/0323/164241_IA6i_3284589.png)

4.下载.mobileprovision描述文件保存到电脑
![](https://static.oschina.net/uploads/space/2017/0323/164253_5VDR_3284589.png)

利用这个工具创建过程极其简单，几个步骤即可创建完成，而且在开发环境使用中，用这个工具创建的证书不受电脑限制，可以多电脑使用。

工具详情 http://www.appuploader.net/blog/