![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/11.png)

## # Appuploader adds a powerful feature

## # Free Apple pay developer account, direct use of ordinary Apple id, you can use Appuploader application ios test certificate, packaged ipa installed to non-jailbreak equipment.

 

Of course, if you want to shelves App Store or need to register a paid Apple developer account.

 

If you just install ios application to your own mobile phone test, now only need to register a common Apple account on the line.

 

Apply ios certificate package ipa test in five steps
 

1. Apply for an Apple account

2. Request ios test certificate (p12)

3. Request ios description file (mobileprovision)

4. Package ipa

5. Install ipa

 

# First, apply for Apple account

 

1, click the Apple id registered address, enter the relevant information registration, if you have an Apple account to see the second step, but also need to log under the Apple Developer Center, agreed to the agreement,

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/101.png) 

Https://appleid.apple.com/account?localang=en_US





2, registered success, or have an Apple account, and log Apple Developer Center

Https://developer.apple.com/account

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/77.png)

Agree to agree to the agreement, click Submit to submit.

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/88-1.png)

So you can log in Appuploader, create ios test certificate.

 

# Second, apply for ios test certificate (p12)

 

Use the Appuploader tool to apply for an iOS certificate directly in Windows

 

[Install Appuploader Tutorial](http://www.applicationloader.net/blog/en/18.html)

 

1, open Appuploader, with ordinary Apple account login

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/0-1.png)


If this prompt indicates that you have not agreed to the agreement at the Apple Developer Center, see the second step in the first big step.

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/122-1.png)

2, there is a sign up without a tube, fork off, select Certification

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/1.png)

3, click the lower right corner + ADD, select the first item ios App development, enter the name (English free), mailbox (free),

Password behind the package ipa to use, to remember, 123 and the like on the line.

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/2.png)

4, click p12 File to download and save the .p12 certificate file

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/3.png)


# Third, apply for ios description file (mobileprovision)

1, return to the software, select Profiles

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/4.png)

2, click the lower right corner + ADD, first select Add appid application identifier, enter the appid, the format is com.com.com this way, there are two points in the middle.

I began to enter the com.ceshi.ceshi wrong suggested that the format is correct, but there is an error, try to modify the next error is not on the line.

I changed the following com.fen.tian, so ok, appid ipa in the packaging to fill, remember well


![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/6.png)
 

3, the next step to add the phone used to test, and first get UUID.

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/1-5.png) 

Use the iPhone or iPad sweep code to choose their own browser safari browser to open the two-dimensional code in the link, you can quickly get UDID

Or connect to the Apple phone assistant to get to.

This is a long list of equipment UUID

04bff1010f1656cde7d60g560d7d897e2821dc88

The same time as

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/1-5.png)

 

Get to UUID, click Add Device, copy it, enter the device name, click ok.

You can add multiple

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/7.png)


 

4, add a good device, fork off, click on the lower right corner of the + ADD, select the first ios App development.

 

Select the newly created appid such as com.fen.tian, check the first step to create the ios certificate p12 , select the equipment to be tested, multiple choice.

Enter the name and click ok to create it.

 ![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/8.png)



 

5, click Download to download save .mobileprovision, description file.

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/07/9.png)


 

# 4. Packing ipa

 



![xcode  builds ipa tutorial](http://www.applicationloader.net/blog/en/821.html) 

4.1Upload your APP package zip to the site

 
![](https://camo.githubusercontent.com/471a0501643dfa1c30f710eae6486ab1573a921a/68747470733a2f2f7170682e65632e71756f726163646e2e6e65742f6d61696e2d71696d672d65303033333038386165366465653662343739643261373261653964383763662e77656270)


 

4.2click Builds Choice iOS Upload ios certificates provisioning profiles

 

![](https://camo.githubusercontent.com/e49b9bcf1c05307f1bd4a79d40e58b84bac124f1/68747470733a2f2f7170682e65632e71756f726163646e2e6e65742f6d61696e2d71696d672d66653831313566303361383863306562643162336364636161323765363039322e77656270)

 

4.3Click the lock icon to enter the password

 
![](https://camo.githubusercontent.com/689e86dc61de86ae60ecf0c180b7d791daa4670f/68747470733a2f2f7170682e65632e71756f726163646e2e6e65742f6d61696e2d71696d672d62373433663630373439663862356331336233376666383161666564636237662e77656270)


 

4.4Click Rebuild Identification certificate construction IPA

 
![](https://camo.githubusercontent.com/026a3a33595ff5803c451f9bca7eaca8babd580f/68747470733a2f2f7170682e65632e71756f726163646e2e6e65742f6d61696e2d71696d672d31366438303662343534366666666531653733386637333334633232383334352e77656270)


 

4.5After the completion of the compiler to download the IPA package

 

![](https://camo.githubusercontent.com/a06a069272a8f5b034c5e16308525e2459fb1b00/68747470733a2f2f7170682e65632e71756f726163646e2e6e65742f6d61696e2d71696d672d37663031653034306535346638646535333266313636323366373532653038642e77656270)

 

 

# Fifth, install ipa

 

1, download love apples assistant, connect the phone, Apple’s official iTunes assistant can not install, do not use this.

Https://www.i4.cn/

 

Click on the application of the game, click on the import installation, select the newly packaged ipa package.

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/111-1.png)


 

2, ipa will be automatically installed, the type is jailbreak version, after the success of the installation of personal genuine, because it is a personal ios certificate package, no shelves App Store.

 

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/222-1.png)


![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/333-1.png)
 

3, the installation of the first successful application will appear the following tips, with the test certificate or enterprise certificate package ipa will be so, need to set up.

Click on the settings, enter the generic, drop-down selection file and device management.

 ![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/QQ%E5%9B%BE%E7%89%8720170725124606-1.jpg)
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/QQ%E5%9B%BE%E7%89%8720170725124644-1.jpg)


 

4, click on the developer application of the following account, trust, and then you can start the application, not prompted.

 ![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/QQ%E5%9B%BE%E7%89%8720170725124636-1.jpg)
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/QQ%E5%9B%BE%E7%89%8720170725124628-1.jpg)
