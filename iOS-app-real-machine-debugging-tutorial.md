![](http://www.applicationloader.net/blog/wp-content/uploads/2017/05/5247826e8ab4ca05e959b9faae8f8359.png)

Issue certificates to app store and publish test ad hoc certificates


Where is the difference between the ad hoc certificate and the development certificate? If your tester (team of testers, customers) can be test equipment before you, directly inserted into the MAC on your development machine, you can directly to the program “irrigation” in the development of the certificate is enough, do not need the ad hoc certificate.


What if tester’s iOS device doesn’t allow you to program? You have to package (Archive) your program, and then sent to your tester, let him through the iTunes installation, it requires the ad hoc certificate.


The real machine debugging certificate need to add mobile phone ID Developer Center, created by mobile phone ID test certificate, even if your mobile phone can not escape, installation and commissioning.

 

The real machine debugging is divided into five steps

1, add debugging equipment
2, apply for iOS debugging certificate
3, configuration and debugging description file
4, iOS packaging IPA
5, installed to the phone debugging

.
Add test equipment

.
1, get UDID

The use of iPhone or iPad own browser scan the following two-dimensional code, you can quickly get UDID

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/1-9.png)
​

 

2, log on to the developer center, add the device, select Devices, click on the upper right corner +.

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/2-9.png)


![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/3-9.png)

 

 

3, enter the device name and device UDID, click all the way to create.

 ![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/4-7.png)

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/5-6.png)



 

 

# Two, create a release test certificate

IOS certificate application here to use a tool Appuploader, you can quickly create. P12 and .mobileprovision iOS certificate file.


[Appuploader installation tutorial](http://www.applicationloader.net/blog/en/18.html)


1, open the software, select Certification.

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/6-4.png)


 

2, click on the +ADD option to issue the certificate options, click +ADD to select the developer certificate options, enter the certificate name, mailbox, certificate password, click OK to create.

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/7-4.png)


 

3, download and save the certificate file (.P12)

 

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/8-2.png)

 

 

# Three, create a release test description file

1, select Profiles, click +ADD to select the developer description file options

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/9.png)


 

2, click on the +ADD to select the test description file (AD HOC), select the appid, check the association before the creation of the issue of the certificate, check to be used to test the device, enter the name, click OK to create.

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/10-1.png)

 

3, Download save (.Mobileprovision) file

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/04/11-4.png)


 

# Four, iOS packaging IPA

phonegap Example

 

1、Upload your APP package zip to the site

 

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/05/4.1-2.png)

 

2、click Builds Choice iOS Upload ios certificates provisioning profiles

 

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/05/4.2-1.png)

 

3、Click the lock icon to enter the password

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/05/4.3-1.png)

 

4、Click  Rebuild Identification certificate construction IPA

 
![](http://www.applicationloader.net/blog/wp-content/uploads/2017/05/4.4-1.png)


 

5、After the completion of the compiler to download the IPA package

 

![](http://www.applicationloader.net/blog/wp-content/uploads/2017/05/4.5-1.png)

 

 

# five、Install IPA to phone test

 

The generated IPA package, through the apple assistant installed to the phone debugging