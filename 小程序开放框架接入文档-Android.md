## 小程序开放框架（安卓版）接入文档

### 一、产品简介

微信小程序框架(Wechat Mini-Program Framework)，又称WMPF，是一套运行环境，能让硬件在脱离微信客户端的环境下，运行微信小程序。小程序WMPF框架能力现已支持安卓设备。

### 二、产品能力

小程序在硬件设备上的能力，与微信上运行的小程序对齐，开发者可以借助微信基础能力为硬件赋能，例如：

* 连接用户（用户授权信息 / 用户关系链体系 ）
* 触达用户（小程序订阅通知 / 公众号订阅服务）
* 转化用户（支付营销能力 / 卡包卡券能力）

### 三、产品价值

对于硬件开发者：

* 开发成本低：开发者无需再投入高成本，对App作开发或维护更新，小程序可以联网更新，即更即用，小程序对硬件占用的内存更可控。
* 内容生态丰富：微信小程序生态中有丰富的内容服务，硬件可以直接运行现网的小程序内容，为用户提供完善的服务。

对于小程序开发者：

* 打通线上线下：小程序与越来越多线下硬件实现了连接，小程序获得更多线下场景的渠道流量，实现了线上线下服务融合，流量互通。 
* 跨终端运行：仅需完成一次开发，即可满足小程序跨端运行，适配成本低。

### 四、使用场景

WMPF小程序框架，可以应用在各行各业的安卓系统平板电脑、大屏设备等硬件，提供低成本屏幕互动解决方案，可接入设备包括但不限于：

* 智慧零售：收银机 / 排号机 / 商场导航屏 / 自动贩卖机 / 点餐平板 / 互动广告屏幕等
* 家用及娱乐设备：智能冰箱 / 跑步机 / 电视机 / KTC点唱机等
* 公共服务：医院挂号机 / 图书租赁设备 / 美术馆办卡机等
* 办公设备：教育平板 / 会议终端 / 会议投屏等

### 五、接入申请

1. 注册账户：在 [https://wecooper.weixin.qq.com](https://wecooper.weixin.qq.com) 注册账户  [查看详情]()
2. 开通功能：进入“功能-微信小程序框架”，点击“申请开通”，通过审核后即可阅览相关的文档材料。[查看详情]()
3. 添加机型：在“首页-设备管理”中，添加希望上线小程序框架的设备类型，随后添加具体机型，“接入业务模块”项勾选“微信小程序框架”。 [查看详情]()
![Alt text](./image/5.png)
4. 上传接口：完成设备及机型添加后，需要在“首页-上传接口”中，输入APPID。[查看详情]()
5. 开发实现：根据“微信小程序框架”内提供的文档材料，或通过本文档中“六、开发指引”，完成小程序框架能力的开发。
6. 绑定小程序：完成开发后，需在“微信小程序框架-小程序管理”页面输入APPID，绑定该硬件设备要运行的小程序。[查看详情]()

### 三、开发文档

#### （一）  小程序开放框架接入流程

定制WMPF-client，关键流程如下：

**0 发送设备激活请求 IPCInvokerTask_IPCInvokerTask_ActivateDevice**：

注：ProductId，keyVersion，deviceId和signature的获取流程和方式见[硬件注册步骤](硬件注册步骤)，以此保证设备合法的前提下，未登录时也可运行小程序。

代码示例如下：

```java
WMPFActivateDeviceRequest request = new WMPFActivateDeviceRequest()
request.baseRequest = WMPFBaseRequestHelper.checked()
request.productId = 1
request.keyVersion = 2
request.deviceId = "Your DEVICE ID"
request.signature = "Your SIGNATURE"
WMPFIPCInvoker.invokeAsync(
      request,
      IPCInvokerTask_ActivateDevice.class,
      new IPCInvokeCallback<WMPFActivateDeviceResponse>() {
          @Override
          public void onCallback(WMPFActivateDeviceResponse response) {
              // process result
          }
      });
```

**1 发送授权请求 IPCInvokerTask_AuthorizeNoLogin或者是IPCInvokerTask_Authorize**：

注：DeviceTicket和Ticket的获取流程和方式见WMPF Client Demo的示例代码OpenSdkTestUtil.java

代码示例如下：

```java
WMPFAuthorizeNoLoginRequest request = new WMPFAuthorizeNoLoginRequest()
request.baseRequest = WMPFBaseRequestHelper.checked()
request.ticket = "Your SDK Ticket"
request.appId = "Your AppId"
request.scope = "snsapi_userinfo,snsapi_runtime_apk"
WMPFIPCInvoker.invokeAsync(
      request,
      IPCInvokerTask_AuthorizeNoLogin.class,
      new IPCInvokeCallback<WMPFAuthorizeNoLoginResponse>() {
          @Override
          public void onCallback(WMPFAuthorizeNoLoginResponse response) {
              // process result
          }
      });
```

```java
WMPFAuthorizeRequest request = WMPFAuthorizeRequest()
request.baseRequest = WMPFBaseRequestHelper.checked()
request.ticket = ticket
request.appId = appId // OpenSDK AppId for App
request.scope = "snsapi_userinfo,snsapi_runtime_apk"
WMPFIPCInvoker.invokeAsync(
      request,
      IPCInvokerTask_Authorize.class,
      new IPCInvokeCallback<WMPFAuthorizeResponse>() {
          @Override
          public void onCallback(WMPFAuthorizeResponse response) {
              // process result
          }
      });
```

**2.发送启动小程序请求 IPCInvokerTask_LaunchWxaApp：**
注：仅在仅在激活设备成功的前提下能调用成功
代码示例如下：

```java
WMPFLaunchWxaAppRequest request = new WMPFLaunchWxaAppRequest()
request.baseRequest = WMPFBaseRequestHelper.checked()
request.appId = "Your AppId"
request.path = "Target Wxa Path"
request.isNoLogin = true

WMPFIPCInvoker.invokeAsync(
      request,
      IPCInvokerTask_LaunchWxaApp.class,
      new IPCInvokeCallback<WMPFLaunchWxaAppResponse>() {
          @Override
          public void onCallback(WMPFLaunchWxaAppResponse response) {
              // process result
          }
      });
```

**3.当不需要运行小程序的时候，可发送取消授权请求: IPCInvokerTask_Deauthorize：**

代码示例如下：

```java
WMPFDeauthorizeRequest request = new WMPFDeauthorizeRequest()
request.baseRequest = WMPFBaseRequestHelper.checked()

WMPFIPCInvoker.invokeAsync(
      request,
      IPCInvokerTask_Deauthorize.class,
      new IPCInvokeCallback<WMPFDeauthorizeResponse>() {
          @Override
          public void onCallback(WMPFDeauthorizeResponse response) {
              // process result
          }
      });
```

#### （二）如何开发小程序

1.  API 在小程序框架内与微信客户端内的输入输出一致，按照小程序文档中方式使用即可；
2.  有部分 API 可能尚未支持，例如扫码/多线程，具体支持能力请查阅附录 《开放框架1.0能力表》
3.  开发工具同样为微信开发者工具。

#### （三）硬件设备上如何调试小程序

安装微信开发者工具，打开项目或者是修改代码后，点击「预览」即可将本地代码上传到微信后台服务器，生成二维码。开发者在硬件设备的发送请求应用上，可通过IPCInvokerTask_LaunchWxaAppByQrCode的请求，来进行真机调试。

具体实现可参考示例DEMO代码-远程调试：

```java
WMPFLaunchWxaAppByQRCodeRequest request = new WMPFLaunchWxaAppByQRCodeRequest()
request.rawData = "QRCODE DATA";
WMPFIPCInvoker.invokeAsync(
      request,
      IPCInvokerTask_LaunchWxaAppByQrCode.class,
      new IPCInvokeCallback<WMPFLaunchWxaAppByQRCodeResponse>() {
          @Override
          public void onCallback(WMPFLaunchWxaAppByQRCodeResponse response) {
              // process result
          }
      });
```

### 附录

1.《开放框架1.0能力表》
![Alt text](./image/1.png)
