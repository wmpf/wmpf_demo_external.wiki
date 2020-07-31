和WMPF-Client-demo一样，你需要集成wmpf-cli.aar，才能顺利的和WMPF-Service交互。wmpf-cli.aar中集成了交互的数据类，序列化工具，IPC调用能力

### 交互模型

* Task: 我们提供的WMPF Service中定义了一组Task，一个Task可以理解为一个API，定义了某种服务，比如用于激活设备的`IPCInvokerTask_ActivateDevice`，用于启动小程序的`IPCInvokerTask_LaunchWxaApp`
* WMPFRequest：Task的请求参数
* WMPFResponse：Task请求的响应

notice: 这里的协议都是强类型的，所以只能用我们定义好的数据类来发起请求和获取应答。同样，也只能用我们封装好的`WMPFIPCInvoker.class`来发起请求

![Alt text](./image/6.png)

#### 例子

```kotlin
findViewById<Button>(R.id.btn_init_wmpf_activate_device).setOnClickListener {
Api.activateDevice(Constants.PRODUCTID, Constants.KEYVERSION,
                    Constants.DEVICEID, Constants.SIGNATURE, Constants.APP_ID)
                    .subscribe({
                        Log.i(TAG, "success: $it")
                        InvokeTokenHelper.initInvokeToken(this, it.invokeToken)
                        postToMainThread(Runnable {
                            Toast.makeText(this, String.format("init finish, err %d",
                                    it?.baseResponse?.ret), Toast.LENGTH_SHORT).show()
                        })
                    }, {
                        Log.e(TAG, "error: $it")
                    })
}
```
以激活设备为例，用户点击到激活设备的按钮后，代码将请求的参数传入了`Api.activateDevice()`并且订阅了结果
```kotlin
object Api {

    fun activateDevice(productId: Int, keyVerion: Int,
                       deviceId: String, signature: String, hostAppId: String): Single<WMPFActivateDeviceResponse> {
        return Single.create {
            val request = WMPFActivateDeviceRequest().apply {
                this.baseRequest = WMPFBaseRequestHelper.checked()
                this.productId = productId
                this.keyVersion = keyVerion
                this.deviceId = deviceId
                this.signature = signature
                this.hostAppId = hostAppId
            }

            var result = WMPFIPCInvoker.invokeAsync<IPCInvokerTask_ActivateDevice, WMPFActivateDeviceRequest, WMPFActivateDeviceResponse>(
                    request,
                    IPCInvokerTask_ActivateDevice::class.java,
                    object : IPCInvokeCallbackEx<WMPFActivateDeviceResponse> {
                        override fun onBridgeNotFound() {
                            it.onError(Exception("bridge not found"))
                        }

                        override fun onCallback(response: WMPFActivateDeviceResponse) {
                            it.onSuccess(response)
                        }
                    })

            if (!result) {
                it.onError(Exception("invoke activateDevice fail"))
            }
        }
    }
}
```
在`activateDevice`方法中，发起了真正的请求。这里先组装`WMPFActivateDeviceRequest`，然后调用
`WMPFBaseRequestHelper.checked()`对基本的字段进行检查，最后调用` WMPFIPCInvoker.invokeAsync<IPCInvokerTask_ActivateDevice, WMPFActivateDeviceRequest, WMPFActivateDeviceResponse>(task,request,response)`发起请求，请求的响应将在第三个参数中callback回来

##### 更多示例代码可参考[该文档](https://developers.weixin.qq.com/doc/oplatform/Miniprogram_Frame/#%E5%85%AD%E3%80%81%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95)

### Task清单

* [IPCInvokerTask_ActivateDevice](#IPCInvokerTask_ActivateDevice)
* [IPCInvokerTask_ActiveStatus](#IPCInvokerTask_ActiveStatus)
* [IPCInvokerTask_ActivateDeviceByIoT](#IPCInvokerTask_ActivateDeviceByIoT)
* [IPCInvokerTask_Authorize](#IPCInvokerTask_Authorize)
* [IPCInvokerTask_AuthorizeStatus](#IPCInvokerTask_AuthorizeStatus)
* [IPCInvokerTask_InitWxFacePayInfo](#IPCInvokerTask_InitWxFacePayInfo)
* [IPCInvokerTask_AuthorizeByWxFacePay](#IPCInvokerTask_AuthorizeByWxFacePay)
* [IPCInvokerTask_NotifyActivateDevice](#IPCInvokerTask_NotifyActivateDevice)
* [IPCInvokerTask_Deauthorize](#IPCInvokerTask_Deauthorize)
* [IPCInovkerTask_SetPushMsgCallback](#IPCInovkerTask_SetPushMsgCallback)
* [IPCInvokerTask_LaunchWxaApp](#IPCInvokerTask_LaunchWxaApp)
* [IPCInvokerTask_LaunchWxaAppByQrCode](#IPCInvokerTask_LaunchWxaAppByQrCode)
* [IPCInvokerTask_CloseWxaApp](#IPCInvokerTask_CloseWxaApp)
* [IPCInvokerTask_ManageBackgroundMusic](#IPCInvokerTask_ManageBackgroundMusic)
* [IPCInvokerTask_NotifyBackgroundMusic](#IPCInvokerTask_NotifyBackgroundMusic)
* [IPCInvokerTask_PreloadRuntime](#IPCInvokerTask_PreloadRuntime)
* [IPCInvokerTask_InitGlobalConfig](#IPCInvokerTask_InitGlobalConfig)

### Task文档

#### IPCInvokerTask_ActivateDevice

用于激活设备

##### 调用参数

参考[硬件注册步骤](硬件注册步骤)进行注册后，方可获取到`productId`, `keyVersion`, `deviceId`, 
`signature`

| 参数              | 说明 |
| ----  | -------- |
|  productId    |  产品Id        |
|keyVersion|key版本|
|deviceId|设备Id|
|signature|签名|
|hostAppId|移动应用的AppId,[微信开放平台](https://open.weixin.qq.com)申请|

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
|  invokeToken    |调用凭证，用于后续操作|

#### IPCInvokerTask_ActivateDeviceByIoT

支付设备通过IOT方式直接激活设备

##### 调用参数

| 参数              | 说明 |
| ----  | -------- |
|hostAppId|移动应用的AppId,[微信开放平台](https://open.weixin.qq.com)申请|

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
|  invokeToken    |调用凭证，用于后续操作|

#### IPCInvokerTask_ActiveStatus

判断设备是否激活，建议激活前调用该接口检查，避免重复激活耗时

##### 调用参数

无参数

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
|  isActive    |设备是否激活|


#### IPCInvokerTask_Authorize

用于调起二维码登录

##### 调用参数

| 参数              | 说明 |
| ----  | -------- |
|needOauthCode| 是否需要微信登录凭据。默认为false，若为true,需确认该hostAppid是否有开发者资质，否则无效 |

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
|oauthCode| 微信登录授权凭据，详细见[文档](https://developers.weixin.qq.com/doc/oplatform/Mobile_App/WeChat_Login/Development_Guide.html) |

#### IPCInvokerTask_AuthorizeStatus

判断设备是否存在用户登录

##### 调用参数

无参数

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
|isAuthorize|设备是否存在用户激活|

#### IPCInvokerTask_InitWxFacePayInfo

支付设备预注入人脸登录&支付相关信息

##### 调用参数

| 参数              | 说明 |
| ----  | -------- |
|wxFacePayInfo|人脸登录信息json字符串. (此对象包括的参数和获取[扣款码](https://pay.weixin.qq.com/wiki/doc/wxfacepay/develop/sdk-android.html#%E4%BA%BA%E8%84%B8%E6%94%AF%E4%BB%98%E5%87%AD%E8%AF%81-getwxpayfacecode)接口中的入参是一致的)|
其中wxFacePayInfo包含，详细见wmpf-demo代码示例:
|face_authtype| "FACEPAY" 协定类型,FACEPAY，表示人脸支付|
|appid| 商户号绑定的公众号/小程序 appid|
|mch_id |商户号|
|store_id |门店编号|
|out_trade_no |商户订单号，须与调用支付接口时字段一致，该字段在在face_code_type为"1"时可不填，为"0"时必填|
|total_fee |订单金额(数字), 单位分. 该字段在在face_code_type为"1"时可不填，为"0"时必填|
|authinfo |调用凭证。获取方式参见: [get_wxpayface_authinfo](https://pay.weixin.qq.com/wiki/doc/wxfacepay/develop/sdk-android.html#%E8%8E%B7%E5%8F%96%E8%B0%83%E7%94%A8%E5%87%AD%E8%AF%81-get-wxpayface-authinfo)|
|ignore_update_pay_result |1 是否需要商户App更新支付结果|


##### 返回参数

无参数

#### IPCInvokerTask_AuthorizeByWxFacePay

人脸登录(需先注入人脸登录信息)

##### 调用参数

无参数

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
|resultJson| 返回人脸sdk的登录结果 |

#### IPCInvokerTask_Deauthorize

用于注销登录态

##### 调用参数

无参数

##### 返回参数

无参数

#### IPCInvokerTask_NotifyActivateDevice

用于通知激活成功的callback

##### 调用参数

无参数

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
|isActive| 是否已成功激活 |

#### IPCInovkerTask_SetPushMsgCallback

用于注册callback以获得推送消息内容

##### 调用参数

无参数

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
| msgBody | 推送消息的内容 |

#### IPCInvokerTask_LaunchWxaApp

用于拉起某个小程序

##### 调用参数

| 参数              | 说明 |
| ----  | -------- |
| appId | 小程序的appId |
|~~isNativeView~~| 无意义，请忽略 |
| path | 要启动的小程序的页面路径 |
|appType|0:正式版 1:开发版[a.k.a测试版] 2:体验版|
|forceRequestFullscreen|true则强制小程序全屏运行|
|landscapeMode|WMPF1.0.1起支持 0:和微信行为保持一致;1:和微信行为保持一致，但允许在请求pageOrientation失败的情况下展示小程序;2:强制横屏并居中以16:9显示，忽略pageOrientation配置|

##### 返回参数

无参数

#### IPCInvokerTask_LaunchWxaAppByQrCode

用于扫码拉起某个小程序

##### 调用参数

| 参数              | 说明 |
| ----  | -------- |
| rawData | 二维码识别数据 |
|isNativeView| 是否需要NativeView |

##### 返回参数

无参数


#### IPCInvokerTask_CloseWxaApp

用于关闭小程序

##### 调用参数

| 参数              | 说明 |
| ----  | -------- |
| appId | 要关闭的小程序的appId |

##### 返回参数

无参数

#### IPCInvokerTask_ManageBackgroundMusic

用于管理背景音频

##### 调用参数

| 参数              | 说明 |
| ----  | -------- |
| showManageUI | 是否显示管理页面 |
|forceRequestFullscreen|true则强制小程序全屏运行|

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
| songName | 正在播放的音乐名称 |
|currentPos|播放到的位置，单位：ms|
|totalDuration|音轨长度，单位：ms|
|pause|是否暂停|

#### IPCInvokerTask_NotifyBackgroundMusic

##### 调用参数

| 参数              | 说明 |
| ----  | -------- |
| notify | 是否监听背景音频变化,true为监听,false为取消监听|

##### 返回参数

| 参数              | 说明 |
| ----  | -------- |
| state | START:1 RESUME:2 PAUSE:3 STOP:4 COMPLETE:5 ERROR:6|


#### IPCInvokerTask_PreloadRuntime

触发预加载小程序的运行时，以提升小程序打开速度

预载一次即可，若重复调用会重新预载，结合自身业务调用即可，建议一般使用完一个小程序即可在空闲时机去做预载

##### 调用参数

无参数

##### 返回参数

无参数

#### IPCInvokerTask_InitGlobalConfig

设置Wmpf全局配置 现支持a.配置小程序登出or关闭行为

##### 调用参数

| 参数              | 说明 |
| ----  | -------- |
| globalConfigJson | json字符串格式: a.closeButtonActionType 控制点击关闭按钮行为 1为弹出登出or关闭选择框，2为直接登出，3直接关闭 |

##### 返回参数

无参数