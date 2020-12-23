#### Wmpf-Demo
##### 1.启动小程序时是否每次都需要调用ActivateDevice,Authorize接口:
ActivateDevice要用于对请求的三方App的鉴权，因此必须调用，建议是每次调用接口时若返回未激活错误码都重新走一遍激活接口，以及进程起来时激活。
Authorize用于小程序登录，登录后小程序调用wx.login能拿到正确的code，从而获取到用户相关信息，接入方可根据场景决定是否需要调用此接口。
<br>

##### 2.小程序调用Authorize or AuthorizeByWxFacePay接口后报错，登陆失败，errMsg包含错误码10006.
应用无小程序登录权限
a.检查wecooper上是否有注册过对应deviceId的设备，可通过查询设备状态确认；
b.若未查询找到相关设备or查询参数有误，请重新调用addDevice注册设备，并填入**正确**的deviceId以及modelName.
ps:支付设备的modelName请在商户支付商户平台查找

##### 3.替换移动应用AppId后，启用小程序异常:
开发版小程序和体验版小程序，检查是否提前登录；
正式版小程序，检查是否移动应用AppId和小程序AppId是否有绑定关系.
ps:绑定流程见内测文档.
<br>

##### 4.调用LaunchWxaApp超时，未响应:
一般是WMPF Service未正确启动，导致无法响应，可监听IPCInvokeCallbackEx相关error
<br>

##### 5.manageBackgroundMusic和notifyBackgroundMusic区别:
manageBackgroundMusic用于跳进小程序背景音频管理页面,并且能获得当前播放音频的相关信息;
notifyBackgroundMusic用于监听小程序背景音频状态变化，如音频播放暂停，恢复等，重复监听会覆盖上次调用.具体可见示例Demo Api
<br>

##### 6.调用接口报invokeToken err错误:
首先需要调用activateDevice接口，并利用InvokeTokenHelper.initInvokeToken保存在本地,每次请求需要带上.
<br>

##### 7.IPCInvoker not initialize:
检查接入App Application是否有继承WMPFApplication.
<br>

##### 8.小程序二维码登录后，接入方App能否拿到扫码用户的身份信息:
Authorize接口会返回oauthCode，即可走原流程获取相关信息，具体代码见示例Demo MainActivity中的实现.
<br>

##### 9.预载时机:
预载一次即可，若重复调用会重新预载，结合自身业务调用即可，建议一般使用完一个小程序即可在空闲时机去做预载
<br>

##### 10.小程序scanCode接口支持第三方提供扫码界面，处理扫码逻辑后返回给wmpf，具体步骤如下:
a.接入方需提供一个Action为com.tencent.wmpf.action.WMPF_SCAN_CODE的可被外界访问到的Activity，这个Ativity会在wmpf中调用scanCode接口后被调起

b.接入方需要在此Activity接收扫码的参数，参数位于Intent的Extra中，参数如下
Extra Data: key_time_stamp：类型 long, 调用时间戳
            key_token：类型 string，调用验证，格式为MD5(appid + "_" + time_stamp)
            key_only_from_camera：类型 boolean，是否只能从相机扫码，不允许从相册选择图片，默认false
            key_scan_type：类型 StringArray，扫码类型，默认['barCode', 'qrCode']，可选值barCode，qrCode，datamatrix，pdf417

c.当扫码完成，并且处理完扫码结果后，需要将结果以setResult(code, resultIntent)的形式回传给wmpf框架，注意这里需要处理两个情景，扫码流程成功setResult(RESULT_OK, resultIntent)和扫码流程中断setResult(RESULT_CANCELED, resultIntent)。resultIntent中需要带上扫码结果数据，存放在Extra中。参数如下
Extra Data: key_scan_result_code_type：类型 string, 扫码类型，可选值QR_CODE，AZTEC，CODABAR，CODE_39，CODE_93，CODE_128，DATA_MATRIX，EAN_8，EAN_13，ITF，MAXICODE，PDF_417，RSS_14，RSS_EXPANDED，UPC_A，UPC_E，UPC_EAN_EXTENSION
            key_scan_result：类型 string，扫码结果
            key_scan_result_raw：类型 byteArray，扫码结果的原始byteArray数据

特殊场景说明：如果接入方的扫码界面被调起，但是由于一些原因无法完成扫码需求，需要回到wmpf自带的扫码界面进行接下来的流程，可以将resultCode置为-2，即setResult(-2)，这样将会在退出接入方被调起的扫码界面后回到wmpf自带的扫码界面
<br>

##### 11.替换移动应用AppId后,OpenSdkTestUtil相关调用异常:
检查appid和appsecret是否匹配，该流程复用的是线上获取accessToken和sdkTicket的流程，可搜索相关代码参考.
ps:(重点)示例代码为了演示将该appsecret放于客户端，接入app应把该流程移到服务端，避免风险。
<br>

##### 12.小程序调用[WMPF调用通道](https://github.com/wmpf/wmpf_demo_external/wiki/WMPF-%E8%B0%83%E7%94%A8%E9%80%9A%E9%81%93(Invoke-Channel))相关接口后，Wmpf-Cli端未收到请求.
检查是否在AndroidManifest中配置了相关provider.
<br>

##### 13.调用人脸登录接口AuthorizeByWxFacePay出现异常:
A.检查人脸App版本是否正确; B.检查InitWxFacePayInfo入参是否正确,如appid,mchid等.
<br>

##### 14.Wmpf流量消耗参考:
- 激活登录流程:80k
- 启动小程序: 首次(包含下载代码包) 平均值4m; 非首次 20k
- 静置24h: 4m
- 高频使用1h: 包含框架和小程序消耗，建议参考自身业务运行小程序评估，不同小程序差异较大，如小程序示例1m(基本是框架消耗)，电商类小程序4-6m，直播类小程序70-80m等
<br>

#### 设备激活&硬件注册流程

##### 1.mmiot_scdsa_sign怎么使用？
本质上是一段sh脚本,可在linux或者是mac环境下运行,同时必须保证环境安装了openssl.
具体用法见硬件注册流程doc.
<br>

##### 2.mmiot_scdsa_sign.sh: command not found
一般是权限问题, 亲测sudo bash ./mmiot_ecdsa_sign.sh 可行.
<br>

##### 3. .mmiot_scdsa_sign.sh gen_ecdsa_key 后面参数可任意指定文件
<br>

##### 4.检查签名是否成功:
a.可用verify_ecdsa_sign检查;
b.可提换掉示例demo的productId,deviceId,keyVersion和signature，查看运行是否正常，
如若不正常a.一般是参数传入错误;b.openssl版本不对，请更新版本再试
<br>

##### 5.deviceId怎么获得？
一般是接入方根据imei或者是sn号生成的独一无二的设备标识即可，然后到平台侧进行注册.
ps:格式为1k一下字符串.
<br>

##### 6.生成签名即为base64后的字符串，可直接替换掉示例demo的signature. ps:不需要换行符.
<br>

##### 7.烧录的具体是指:
平台侧不关心具体参数是如何获得的，理论上需要接入方保证签名安全, 烧录的意思是要将签名放在安全存储区or本地配置文件or出厂配置文件,也可以是接入方服务器,这里不建议是存到sd卡，风险较大.
<br>

##### 8.平板上小程序卡在loading页无法加载：

请将设备屏幕方向锁定在横屏或者竖屏，再启动小程序