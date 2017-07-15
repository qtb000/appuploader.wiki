![](https://forums.adobe.com/servlet/JiveServlet/showImage/2-9699842-1248471/c58adf586a0a12cc0de55c8b255f5342.png)

Phonegap to build ipa files need to upload ios certificate .p12 and .mobileprovision ios certificate file
 
Here to introduce a detailed process, quick access to ios certificate upload build ipa
 
 
Ios certificate has many types, different environments using different certificates
 
 
ios development certificate (xcode development mobile phone test)
 
 
ios distribution certificate (release shelves App Store)
 
 
ios push certificate (APP push notification)
 
 
ios real machine debugging certificate(installed to non-jailbreak mobile phone test)
 
 
Ios Enterprise Certificate (free shelves App Store to install mobile phone use)
 
 
 
Here to build ipa upload App Store, for example, to create ios distribution certificate
 
 
 
1、Create a iOS release certificate（p12）
 
IOS certificate creation here using a tool Appuploader, you can help in the Windows system to quickly create iOS certificate and upload ipa to the App Store, if there is no Mac can.
 
 [Install Appuploader Tutorial](http://www.applicationloader.net/blog/en/18.html)
 
1, open the Appuploader, select Certification
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248463/1.png)
 
2, click + ADD type will appear a variety of certificate options, according to their own needs to create a certificate type selection.
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248464/2.png)
 
 
iOS App Development
 
 
Apple Push Notification service SSL(Sandbox)
 
 
App Store and Ad Hoc
 
 
Push Notification Auth Key (Sandbox & Producyion)
 
 
Push Notification service SLL(Sandbox & Producyion)
 
 
Pass Type ID Certificate
 
 
Website Push ID Certificate
 
 
Watchkit Services Certificate
 
 
voIP Services Certificate
 
 
Apple Pay Certificate
 
 
3, in order to App Store and Ad Hoc certificate, for example, enter the certificate name, mailbox, password (when packing IPA), click OK to create.
 
![](https://forums.adobe.com/servlet/JiveServlet/showImage/2-9699842-1248465/3.png)
 
4, click p12 File, save the certificate file to the computer.
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248466/4.png)
 
 
2 、create iOS release description file（.mobileprovision）
 
1, open the Appuploader, select Profiles
 
 
![](https://forums.adobe.com/servlet/JiveServlet/showImage/2-9699842-1248467/5.png)
 
 
2, click + ADD, according to the need to select the configuration file type
 
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248468/6.png)
 
iOS App Development
 
 
tvOS App Development
 
 
App Store
 
 
tvOS App Store
 
 
Ad Hoc
 
 
tvOS Ad Hoc
 
 
3, with the release of the description file, for example, before the choice of the developer center to create APP IDs, tick selected, enter the name, click OK to create.
 
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248469/7.png)
 
 
4, click on the Download download, save to the computer
 
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248470/8.png)
 
 
now issued a certificate, the release of the description file are available, you can go pack ipa.
 
 
3、phonegap Build IPA
 
1、Upload your APP package zip to the site
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248472/4.1.png)
 
 
2、click Builds Choice iOS Upload ios certificates provisioning profiles
 
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248473/4.2.png)
 
 
 
3、Click the lock icon to enter the password
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248474/4.3.png) 

 
4、Click Rebuild Identification certificate construction IPA
 
 
![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248475/4.4.png)
 
 
5、After the completion of the compiler to download the IPA package
 
 ![](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-9699842-1248476/4.5.png)