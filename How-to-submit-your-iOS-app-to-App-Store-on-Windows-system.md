We know that in the process of Apple applications, the application for the issuance of the certificate need to use the key string, upload IPA need to use Xcode or Application loader submit the build version, which requires Mac apple computer.

Now a lot of partners cross platform development and application, some children do not have an apple machine, do not Mac, Windows is still easy to pack the shelves iOS APP.

Will use a tool Appuploader, you can Windows, Linux and Mac systems to support our apple applications.

The following describes how to apply for a certificate in the Windows environment and upload IPA process.

From the seven steps are described in detail!

1, create a unique identifier App IDs

2, apply for a certificate issued

3, apply for the release of the description file

4, iTunes Connect create App and fill in the information

5, Windows select the certificate compilation and packaging

6, Windows upload IPA to App Store

7, upload good IPA back to iTunes Connect submit audit

Only need to build a developer account, an auxiliary tool Appuploader, a PC computer, where the Mac can not use the computer.

# Create unique identifier App IDs

APP IDs in the back of the creation of the release file, create APP to use. First open the developer center https://developer.apple.com/cn/, enter the certificate page.

1.1 click on the certificate, ID and accessories files, enter the settings.

![](https://static.oschina.net/uploads/img/201703/16181718_jUpo.jpg)

1.2 App IDs -- > + Click to create a new App ID

![](https://static.oschina.net/uploads/img/201703/16181718_DEpO.jpg)

There are two things you need to fill in:

The first item Name, used to describe your App ID, this casual fill, there is no limit, it is best to project name, so easy to identify their own (not allowed in Chinese)

Second Bundle ID (App ID Suffix), which is your App ID suffix, need to carefully fill out. Used to mark our app so that it has a fixed identity that is directly related to your program. Fill in the form of Explicit App ID: com.company.appName, according to the format to write, write a convenient to remember, to use a lot of back.

Third App Services, the default will select the 2 item, can not be modified, the other according to their own needs to choose the service, and then click Continue to confirm that the next step.

![](https://static.oschina.net/uploads/img/201703/16181718_BVKm.jpg)

Check the ID is not wrong, then click on the Register and then click on the Done to complete the creation of App.


# Two, apply for a certificate issued

Here we need to use the Appuploader. does not need to create a certificate in the Windows
Download and install http://www.appuploader.net/appuploader/download.php

2.1 open the program, enter the Apple Developer Center account, login.

![](https://static.oschina.net/uploads/img/201703/16181719_88mp.jpg)

2.2 select Certification

![](https://static.oschina.net/uploads/space/2017/0322/095037_dIcC_3284589.png)

2.3 click +ADD, here are the development certificate and so on to create options, here to choose the third release certificate.

![](https://static.oschina.net/uploads/img/201703/16181719_n3QK.jpg)

2.4 input, the name of the certificate (optional) mailbox (any mailbox will do) password (later compiled when used) and then click OK

![](https://static.oschina.net/uploads/img/201703/16181720_BeWN.jpg)

2.5 at this time to produce a good release certificate, click p12 File, download the certificate file, save to the computer.

![](https://static.oschina.net/uploads/img/201703/16181720_rlCW.jpg)

This certificate is issued to create a good, very simple.

# Three, apply for the release of the document 

3.1 back to the software click Profiles

![](https://static.oschina.net/uploads/space/2017/0322/095057_dOzQ_3284589.png)

3.2 click +ADD, here are the development of the description file and so on options, select the release of this description file.

![](https://static.oschina.net/uploads/space/2017/0330/113607_fVMK_3284589.png)

3.3 select APP IDs, previously created in the developer center, it will automatically appear.

![](https://static.oschina.net/uploads/img/201703/16181720_YhbF.jpg)

3.4 check the newly created issued a good correlation, enter name, click OK

![](https://static.oschina.net/uploads/img/201703/16181721_YSSV.jpg)

3.5 at this time generated a release description file, click Download to download to save the computer

![](https://static.oschina.net/uploads/space/2017/0322/095128_5LW3_3284589.png)

# Four. Create App in iTunes Connect and fill in the information

4.1 back to the software, click ItunerConnect, enter iTunes Connect to create APP.

![](https://static.oschina.net/uploads/img/201703/16181721_cjmR.jpg)

4.2 Click to enter the new APP, enter your application name, language, suit ID, before the developer center to create the corresponding APP IDs, SKU can not write Chinese, click create.

![](https://static.oschina.net/uploads/img/201703/16181721_iI83.jpg)

4.3 set up the relevant information, category, price and sales service.

![](https://static.oschina.net/uploads/img/201703/16181722_saMj.jpg)

4.4 choose to submit, upload screenshots, fill in APP integrated information, etc..

![](https://static.oschina.net/uploads/space/2017/0322/095153_4Mbc_3284589.png)

4.5 tips here to use Xcode6 or Application loader3.0 submitted to the IPA, which requires Mac apple machine, we are here to achieve the submission under the Windows, so the following will use the tool Appuploader upload ipa.

![](https://static.oschina.net/uploads/img/201703/16181722_ruYQ.jpg)

# Five, select the compilation of the certificate package, where APPcan platform as an example

5.1, choose the completion of the APP, click application package, select the certificate management, iOS certificate, certificate issued and set the password for upload and release before the application description file, click test, APP IDS will automatically appear, then save.

![](https://static.oschina.net/uploads/space/2017/0322/094526_5ORi_3284589.png)

5.2 select the cloud package, iOS package, there is no push the certificate does not check the support push, select the release of the certificate, disable HTTP request is easy to audit.

![](https://static.oschina.net/uploads/space/2017/0321/095501_Cehs_3284589.png)

5.3 set the version number, select the appcan server, click to generate the installation package.

![](https://static.oschina.net/uploads/space/2017/0321/095819_VWKp_3284589.png)

5.4 after the installation is successful, download to save to the computer, the IPA package can be uploaded to the App Store

![](https://static.oschina.net/uploads/space/2017/0321/100417_9lfM_3284589.png)

# Six, Windows environment to upload IPA to App Store

6.1 open the Appuploader program, click Upload.

![](https://static.oschina.net/uploads/img/201703/16181722_kMkX.jpg)

6.2 select the newly generated IAP package

![](https://static.oschina.net/uploads/img/201703/16181722_kv0G.jpg)

6.3Appuploader will automatically upload your IPA, upload successfully. Click detail, you can view the APP information.

![](https://static.oschina.net/uploads/img/201703/16181722_o8k0.jpg)

# Seven, upload good IPA back to iTunes Connect submit audit

7.1 upload the IPA, then back to iTunes Connect, fill in the information into the page, there is a build option before the next to no +, but this button will appear next to a plus, upload successful, click + then there will you just upload APP, click finish to.

![](https://static.oschina.net/uploads/img/201703/16181723_BAUy.jpg)

7.2 set the appropriate APP information, click submit for review.

![](https://static.oschina.net/uploads/img/201703/16181723_Ir9t.jpg)


So far it's done, patiently waiting for the audit.

