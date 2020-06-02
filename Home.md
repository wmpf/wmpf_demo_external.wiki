**我们强烈建议首先阅读[微信小程序硬件框架文档](https://developers.weixin.qq.com/doc/oplatform/Miniprogram_Frame/)
，了解基本概念和流程**

<img  width = "600" src="./image/arch_with_role.png" alt="架构图" align=center />

如图所示，WMPF接入方可以划分为

* 硬件设备开发者
* 设备软件开发者
* 小程序开发者

不同的角色需要了解不同的内容：

#### 硬件设备开发者

1. 在[微信开放平台](https://open.weixin.qq.com/)选择**移动应用开发**，申请**hostAppId**，并得到**AppSecret**。
<img  width = "600" src="./image/sign.png" align=center />
<img  width = "600" src="./image/app_sign_in.png" align=center />

2. 在 [wecooper平台](https://wecooper.weixin.qq.com)注册账户，开通“小程序硬件框架能力”，然后申请绑定需要在硬件上运行的小程序，注册过程中需要填写`deviceId`，注册完成后系统会分配`productId`
<img  width = "600" src="./image/wecooper-sign.png" alt="wecooper接入" align=center />

3. 阅读[硬件注册步骤](https://github.com/wmpf/wmpf_demo_external/wiki/%E7%A1%AC%E4%BB%B6%E6%B3%A8%E5%86%8C%E6%AD%A5%E9%AA%A4)。获取` keyVersion, signature`。**productId**代表某一种产品，如微信相框，每个微信相框都有专属的**deviceId**和**signature**，也就是说出厂的每台微信相框**productId**可以相同，但不可以有相同的**deviceId**和**signature**。**deviceId**和**signature**切不可一码多机共用。**deviceId**和**signature**不一定要hard code在代码中，可以根据机器sn码动态生成，也可以动态下发，保证唯一性即可。`productId, keyVersion, deviceId, signature`这些参数将在后期用于激活设备

4. 阅读[后端文档](https://developers.weixin.qq.com/doc/oplatform/Miniprogram_Frame/deviceId.html)，并上传设备注册信息

#### 设备软件开发者

需要参考[WMPF Client Demo](https://github.com/wmpf/wmpf_demo_external/tree/master/wmpf-demo)定制WMPF Client

1. 在[Releases Page](https://github.com/wmpf/wmpf_demo_external/releases)下载并安装最新版本的WMPF Service apk
2. 在Android Studio中导入运行[wmpf-client-demo](https://github.com/wmpf/wmpf_demo_external/tree/master/wmpf-demo)，并修改[DeviceInfo.kt](https://github.com/wmpf/wmpf_demo_external/blob/master/wmpf-demo/app/src/main/java/com/tencent/luggage/demo/wxapi/DeviceInfo.kt)。该文件需要你填入**硬件设备开发者**获取到的`productId, keyVersion, deviceId, signature`和**设备软件开发者**在步骤1中获取到的`hostAppId, HOST_APPSECRET`
3. 阅读[Service与Client的IPC交互协议](https://github.com/wmpf/wmpf_demo_external/wiki/Service%E4%B8%8EClient%E7%9A%84IPC%E4%BA%A4%E4%BA%92%E5%8D%8F%E8%AE%AE)，了解如何与WMPF Service进行通信，并成功激活设备和launch你的小程序
4. 修改定制你的WMPF Client

#### 小程序开发者

1. 阅读[WMPF专有接口](https://github.com/wmpf/wmpf_demo_external/wiki/WMPF%E4%B8%93%E6%9C%89%E6%8E%A5%E5%8F%A3(JSAPI))，了解如何利用这些专有接口
2. 调整代码，以适配目标设备尺寸
