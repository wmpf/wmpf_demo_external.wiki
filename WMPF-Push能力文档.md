## WMPF Push能力文档

1. 首先需要获取pushToken，有两种获取方式
    1. [通过Task获取PushToken](#通过Task获取PushToken)
    2. [通过JSAPI获取pushToken](#通过JSAPI获取pushToken)
2. WMPF client端调用[IPCInovkerTask_SetPushMsgCallback](#IPCInovkerTask_SetPushMsgCallback)，这个方法会把服务端push下来的消息吐出来
3. 服务端通过[应用推送消息后台接口](#应用推送消息后台接口)push消息，参数为你要推送的msg和步骤1获取的pushToken
4. `IPCInovkerTask_SetPushMsgCallback`收到push的消息

demo中可以快速验证，路径为：WMPF demo-API文档-消息推送

## 应用推送消息后台接口

### 请求地址

`POST https://api.weixin.qq.com/wxa/business/runtime/pushappmsg?access_token=ACCESS_TOKEN`

### 请求参数

Object

请求的 JSON 数据包

| 属性       | 类型   |是否必填 | 说明      |
| ---------- | ------ | -------- | ----------------- |
| msg | string | 是       | 推送消息内容，大小不超过5KB |
| push_token | string |是       | 产品中文名称 |

### 返回值

Object

返回的 JSON 数据包

| 属性       | 类型   | 说明     |
| ---------- | ------ | -------- |
| errcode    | number | 错误代码 |
| errmsg     | string | 错误信息 |

errcode 的合法值

| 值   | 说明           |
| ---- | -------------- |
| 0    | 成功 |
| 40101 | 参数错误 |
| 45002 | 推送内容长度超过限制 |
| 48012 | token无效 |

最终应用上收到的消息内容的 JSON 数据包

| 属性       | 类型   |是否必填 | 说明      |
| ---------- | ------ | -------- | ----------------- |
| msg | string | 是       | 推送消息内容，大小不超过5KB |
| appid | string |是       | 小程序标识 |


#### 注:
1.[Access_Token获取方式](https://developers.weixin.qq.com/doc/offiaccount/Basic_Information/Get_access_token.html)


## 通过JSAPI获取pushToken

`wmpf.getWmpfPushToken()`，获取消息PushToken

### 调用参数
无参数

### 返回参数

| 参数   | 类型           | 说明 |
| ---- | -------------- | -------- |
|  token   | String |  可用于推送消息的token        |
|errMsg|string|成功：ok，错误：详细信息|

## 通过Task获取PushToken
```java
    fun getPushToken(appId: String, callback: (Boolean, String) -> Unit) {
        val request = WMPFPushTokenRequest()
        request.baseRequest = WMPFBaseRequestHelper.checked()
        request.appId = appId
        val result = WMPFIPCInvoker.invokeAsync<
                IPCInvokerTask_getPushToken,
                WMPFPushTokenRequest,
                WMPFPushTokenResponse
                >(request, IPCInvokerTask_getPushToken::class.java) { response ->
            callback(true, response.pushToken)
        }
        if (!result) {
            callback(false, "invoke getPushToken fail")
        }
    }

```

## IPCInovkerTask_SetPushMsgCallback
```java
           WMPFIPCInvoker.invokeAsync<IPCInovkerTask_SetPushMsgCallback,
                    WMPFPushMsgRequest, WMPFPushMsgResponse>(request, IPCInovkerTask_SetPushMsgCallback::class.java) { resp ->
                ui.printlnToView("receive: " + resp.msgBody)
            }
```