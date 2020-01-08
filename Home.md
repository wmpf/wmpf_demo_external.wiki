**我们强烈建议首先阅读[微信小程序框架](https://developers.weixin.qq.com/doc/oplatform/Miniprogram_Frame/)
，对WMPF接入会有很大的帮助**

<img  width = "600" src="https://github.com/kirozhao/wmpf_demo_external/blob/master/doc/image/3.png" alt="架构图" align=center />

如图所示，WMPF接入方可以划分为

* 硬件设备开发者
* 设备软件开发者
* 内容承载小程序开发者

不同的角色需要了解不同的内容：

### 硬件设备开发者

1. 在 [wecooper平台](https://wecooper.weixin.qq.com)注册账户，开通“小程序框架能力”，然后申请绑定需要在硬件上运行的小程序
<img  width = "600" src="https://github.com/kirozhao/wmpf_demo_external/blob/master/doc/image/wecooper-sign.png" alt="wecooper接入" align=center />

2. 阅读[硬件注册步骤](https://github.com/kirozhao/wmpf_demo_external/wiki/%E7%A1%AC%E4%BB%B6%E6%B3%A8%E5%86%8C%E6%AD%A5%E9%AA%A4)。获取`productId, keyVersion, deviceId, signature`。**productId**代表某一种产品，如微信相框，每个微信相框都有专属的**deviceId**和**signature**。这些参数将在后期用于激活设备

#### 设备软件开发者

需要参考[WMPF Client Demo](https://github.com/kirozhao/wmpf_demo_external/tree/master/wmpf-demo)定制WMPF Client

1. 在[微信开放平台](https://open.weixin.qq.com/)选择**移动应用开发**，申请**hostAppId**，并得到**HOST_APPSECRET**
<img  width = "600" src="https://github.com/kirozhao/wmpf_demo_external/blob/master/doc/%E7%A1%AC%E4%BB%B6%E6%B3%A8%E5%86%8C%E6%AD%A5%E9%AA%A4/image/4.png" align=center />

2. 在[Releases Page](https://github.com/kirozhao/wmpf_demo_external/releases)下载并安装最新版本的WMPF Server apk
3. 在Android Studio中导入运行[wmpf-client-demo](https://github.com/kirozhao/wmpf_demo_external/tree/master/wmpf-demo)，并修改[Constants.kt](https://github.com/kirozhao/wmpf_demo_external/blob/master/wmpf-demo/app/src/main/java/com/tencent/luggage/demo/wxapi/Constants.kt)

#### 内容承载小程序开发者

* 使用WMPF涉及到权限的申请等步骤：[小程序开放框架接入文档](小程序开放框架接入文档Android)
* Client和Service端通过IPC进行数据交互，协议见：[Service与Client的IPC交互协议](Service与Client的IPC交互协议)
* WMPF硬件需要注册使用：[硬件注册步骤](硬件注册步骤)
* 后台API文档：[WMPF后台API](WMPF后台API)
* 除了小程序已有的JSAPI，WMPF还拥有一组私有JSAPI，使用方法见文档：[WMPF私有JSAPI](WMPF私有JSAPI)
* [Q&A](Q&A)