# android 14.0 去掉usb授权提示框 默认给予权限

原创
于 2024-07-27 02:45:00 发布
·
2.1k 阅读

·
![](https://csdnimg.cn/release/blogv2/dist/pc/img/newHeart2023Active.png)
![](https://csdnimg.cn/release/blogv2/dist/pc/img/newHeart2023Black.png)

9

·
![](https://csdnimg.cn/release/blogv2/dist/pc/img/tobarCollect2.png)
![](https://csdnimg.cn/release/blogv2/dist/pc/img/tobarCollectionActive2.png)

5

文章标签：

[#android](https://so.csdn.net/so/search/s.do?q=android&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)
[#usb](https://so.csdn.net/so/search/s.do?q=usb&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)
[#usb授权](https://so.csdn.net/so/search/s.do?q=usb%E6%8E%88%E6%9D%83&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)
[#usb授权提示框](https://so.csdn.net/so/search/s.do?q=usb%E6%8E%88%E6%9D%83%E6%8F%90%E7%A4%BA%E6%A1%86&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)
[#授权框](https://so.csdn.net/so/search/s.do?q=%E6%8E%88%E6%9D%83%E6%A1%86&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)

[![](https://i-blog.csdnimg.cn/blog_column_migrate/240da81a22797b557966c4a68201d47e.jpeg?x-oss-process=image/resize,m_fixed,h_224,w_224)

android 14.0 Rom定制化系列讲解
专栏收录该内容](https://blog.csdn.net/baidu_41666295/category_12589344.html "android 14.0 Rom定制化系列讲解")

221 篇文章

¥99.90
¥299.90

已订阅
8折续费

[![](https://csdnimg.cn/release/blogv2/dist/pc/img/iconVIpCrown.png)您已是超级会员，正在免费阅读会员专享内容

查看更多超级会员权益![](https://csdnimg.cn/release/blogv2/dist/components/img/vipIconArrowLeftWhite.png)](https://www.csdn.net/vip?utm_source=bkzl_cjhy_ckqy)

## 1.概述

在14.0的系统rom产品开发中，在进行iot关于插入usb设备的开发过程中,在插入usb设备时会弹出usb授权提示框，也带来一些不便，
这个需要默认授予USB权限，插拔usb都不弹出usb弹窗所以这要从usb授权相关管理页默认给与usb权限，接下来分析下
相关的实现功能流程

## 2.去掉usb授权提示框 默认给予权限的相关代码

```
1. frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbPermissionActivity.java
2. frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbDebuggingActivity.java

AI写代码
```

## 3.去掉usb授权提示框 默认给予权限的相关代码功能分析

在Android中，USB权限相关的操作是通过UsbManager来实现的。UsbPermissionActivity通常用于请求用户授予应用程序访问USB设备的权限。
当应用程序需要访问连接到设备上的USB设备时，可以使用以下步骤触发UsbPermissionActivity,来处理关于usb授权的相关功能，

UsbDebuggingManager实现了Runnable,在run()方法中开启了一个LocalSocket,去读取底层的usb信息,做出响应的操作.
当插入usb设备的时候，弹出的usb授权对话框就是systemui app中的一个activity,如果你只是单纯的想改变这个UI,你现在只要到
/frameworks/base/packages/SystemUI/usb/目录下,找到UsbDebuggingActivity这个类,修改它的布局文件即可.等会再来看下这个类,做了哪些事情.
继续回到上面的分析,你会发现startConfirmation()方法在一个Handler被调用,什么情况下会出发这个Handler呢?原来,

## 3.1UsbPermissionActivity.java关于usb授权弹窗的相关代码

在实现去掉usb授权提示框 默认给予权限的核心功能中，通过分析得知，
在进行usb设备开发的过程中，发现在插入usb后，通过adb shell命令adb shell dumpsys window w |findstr / |findstr name=发现usb授权窗就是UsbPermissionActivity 接下来看下相关代码，是怎么弹窗的
UsbPermissionActivity.java 去掉usb授权提示框

```
1. public class UsbPermissionActivity extends AlertActivity
2. implements DialogInterface.OnClickListener, CheckBox.OnCheckedChangeListener {
3. @Override
4. public void onCreate(Bundle icicle) {
5. super.onCreate(icicle);
6. mUsbPermissionMessageHandler.init(UsbAudioWarningDialogMessage.TYPE_PERMISSION,
7. mDialogHelper);
8. }

10. @Override
11. protected void onResume() {
12. super.onResume();
13. final boolean useRecordWarning = mDialogHelper.isUsbDevice()
14. && (mDialogHelper.deviceHasAudioCapture()
15. && !mDialogHelper.packageHasAudioRecordingPermission());

17. final int titleId = mUsbPermissionMessageHandler.getPromptTitleId();
18. final String title = getString(titleId, mDialogHelper.getAppName(),
19. mDialogHelper.getDeviceDescription());
20. final int messageId = mUsbPermissionMessageHandler.getMessageId();
21. String message = (messageId != Resources.ID_NULL)
22. ? getString(messageId, mDialogHelper.getAppName(),
23. mDialogHelper.getDeviceDescription()) : null;
24. setAlertParams(title, message);

26. // Only show the "always use" checkbox if there is no USB/Record warning
27. if (!useRecordWarning && mDialogHelper.canBeDefault()) {
28. addAlwaysUseCheckbox();
29. }

31. setupAlert();
32. }

AI写代码
```

在实现去掉usb授权提示框 默认给予权限的核心功能中，通过分析得知，
在通过上述UsbPermissionActivity.java 的相关源码分析得知，
在进入UsbPermissionActivity的时候在onCreate中的setupAlert()就是弹出授权框的相关代码 所以去掉授权框，
然后默认授予权限，就需要注释掉相关代码就好 具体修改为:

```
1. diff --git a/frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbPermissionActivity.java b/frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbPermissionActivity.java
2. index 238407a..afeddd4 100644
3. --- a/frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbPermissionActivity.java
4. +++ b/frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbPermissionActivity.java
5. @@ -134,6 +134,9 @@ public class UsbPermissionActivity extends AlertActivity
6. }

8. -         setupAlert();
9. +   //setupAlert();
10. +		Log.d(TAG, "grant usb permission automatically");
11. +		mPermissionGranted = true;
12. +    	finish();

14. }

AI写代码
```

## 3.2 UsbDebuggingActivity.java中给usb授权的相关功能实现

在实现去掉usb授权提示框 默认给予权限的核心功能中，通过分析得知，
在分析UsbDebuggingActivity.java中的相关代码后得知，UsbDebuggingActivity.java就是弹出的usb授权弹窗，所以需要在这里类的UsbDisconnectedReceiver的接收广播中，直接处理默认usb授权的功能，接下来具体分析实现相关的功能

```
1. public class UsbDebuggingActivity extends AlertActivity
2. implements DialogInterface.OnClickListener {
3. @Override
4. public void onCreate(Bundle icicle) {
5. Window window = getWindow();
6. window.addSystemFlags(
7. WindowManager.LayoutParams.SYSTEM_FLAG_HIDE_NON_SYSTEM_OVERLAY_WINDOWS);
8. window.setType(WindowManager.LayoutParams.TYPE_SYSTEM_DIALOG);

10. super.onCreate(icicle);

12. ......
13. final AlertController.AlertParams ap = mAlertParams;
14. ap.mTitle = getString(R.string.usb_debugging_title);
15. ap.mMessage = getString(R.string.usb_debugging_message, fingerprints);
16. ap.mPositiveButtonText = getString(R.string.usb_debugging_allow);
17. ap.mNegativeButtonText = getString(android.R.string.cancel);
18. ap.mPositiveButtonListener = this;
19. ap.mNegativeButtonListener = this;

21. // add "always allow" checkbox
22. LayoutInflater inflater = LayoutInflater.from(ap.mContext);
23. View checkbox = inflater.inflate(com.android.internal.R.layout.always_use_checkbox, null);
24. mAlwaysAllow = (CheckBox)checkbox.findViewById(com.android.internal.R.id.alwaysUse);
25. mAlwaysAllow.setText(getString(R.string.usb_debugging_always));
26. ap.mView = checkbox;
27. window.setCloseOnTouchOutside(false);

29. setupAlert();
30. }
31. private class UsbDisconnectedReceiver extends BroadcastReceiver {
32. private final Activity mActivity;
33. public UsbDisconnectedReceiver(Activity activity) {
34. mActivity = activity;
35. }

37. @Override
38. public void onReceive(Context content, Intent intent) {
39. String action = intent.getAction();
40. if (!UsbManager.ACTION_USB_STATE.equals(action)) {
41. return;
42. }
43. boolean connected = intent.getBooleanExtra(UsbManager.USB_CONNECTED, false);
44. if (!connected) {
45. notifyService(false);
46. mActivity.finish();
47. }
48. }
49. }

AI写代码
```

在实现去掉usb授权提示框 默认给予权限的核心功能中，通过分析得知，
通过上述UsbDebuggingActivity.java中分析得知，
在oncreate中通过注册UsbDisconnectedReceiver的监听广播。当usb状态变化时，连接usb 当未连接时关闭当前窗口
所以可以在此修改默认为false，然后用usb的binder通讯默认授权连接usb
具体修改如下:

```
1. diff --git a/frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbDebuggingActivity.java b/frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbDebuggingActivity.java
2. index 66d5ee1..05cc9a2 100644
3. --- a/frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbDebuggingActivity.java
4. +++ b/frameworks/base/packages/SystemUI/src/com/android/systemui/usb/UsbDebuggingActivity.java
5. @@ -126,10 +126,20 @@ public class UsbDebuggingActivity extends AlertActivity
6. if (!UsbManager.ACTION_USB_STATE.equals(action)) {
7. return;
8. }
9. -            boolean connected = intent.getBooleanExtra(UsbManager.USB_CONNECTED, false);
10. -            if (!connected) {
11. +            //boolean connected = intent.getBooleanExtra(UsbManager.USB_CONNECTED, false);
12. +            boolean connected = false;
13. +			if (!connected) {
14. mActivity.finish();
15. }
16. //增加usb授权的相关代码
17. +
18. +			try {
19. +				 IBinder b = ServiceManager.getService(ADB_SERVICE);
20. +				 IAdbManager service = IAdbManager.Stub.asInterface(b);
21. +				 service.allowDebugging(true, mKey);
22. +				 } catch (Exception e) {
23. +				 	Log.e(TAG, "Unable to notify Usb service", e);
24. +				 }
25. +
26. }
27. }

AI写代码
```