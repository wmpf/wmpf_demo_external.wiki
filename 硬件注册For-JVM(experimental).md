1. 确认你的本机环境有OpenSSL
2. 集成[wmpf-signup-device-multi-platform-util-jvm-0.0.1.jar](https://github.com/wmpf/wmpf_demo_external/blob/master/assets/wmpf-signup-device-multi-platform-util-jvm-0.0.1.jar?raw=true)到你的项目，如果还需要源码可以集成[wmpf-signup-device-multi-platform-util-jvm-0.0.1-sources.jar](https://github.com/wmpf/wmpf_demo_external/blob/master/assets/wmpf-signup-device-multi-platform-util-jvm-0.0.1-sources.jar?raw=true)，你也可以根据下方的地址和命令自己编译该工具 
   - 源码: https://github.com/wmpf/wmpf_demo_external/tree/master/wmpf-activate-util
   - 编译发布到maven local: `./gradlew publishtomavenlocal`
3. 在你的项目中依赖这些程序
   - org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.3.72
   - com.squareup.okhttp3:okhttp:4.7.2
   - com.google.code.gson:gson:2.8.6
   - org.jetbrains.kotlin:kotlin-stdlib-common:1.3.72

4. 仅运行下方示例代码的第0步和第1步，获得公私钥，将公钥文件上传到[wecooper平台](https://wecooper.weixin.qq.com/biz/index.xhtml#/cooperation/?_k=bs0n0b)并获得KeyVersion

需要上传的公钥格式如下：

```base
-----BEGIN PUBLIC KEY-----
<BASE64 ENCODED DATA>
-----END PUBLIC KEY-----
```

![Alt text](./image/upload_key.png)

5. 在wecooper平台获取到model-name和product-id

6. 参考示例代码，完成后续步骤

```kotlin
class SampleTestsJVM {
    @Test
    fun testSignUpDevice() {
        println("platform: " + getPlatformName())
        // 0. 设置该脚本的工作目录
        WmpfDeviceSignUpUtil.workingDir = System.getProperty("java.io.tmpdir")
        // 1. 生成公私钥
        // 如果你已经有一对公私钥，分别将公私钥的文件名命名为wmpfPublicKeyPath.key和wmpfPrivateKeyPath.key，放在workingDir下面即可，脚本会自动读取
        // 如果workingDir下没有找到公私钥，脚本会自动生成一组
        val (privateKey, publicKey) = WmpfDeviceSignUpUtil.getPrivateKeyPublicKeyPair()
        println("public key = [$publicKey]")
        val productId = "your-product-id-from-we-cooper"
        val deviceId = "your-customized-device-id"
        // TODO 上传公钥到wecooper平台
        // 2. 获取Signature
        val signature = WmpfDeviceSignUpUtil.getSignature(
            productId,
            deviceId,
            privateKey
        )
        println("signature = [$signature]")
        val deviceInfo = DeviceInfo()
        deviceInfo.model_name = "your-model-name"
        deviceInfo.product_id = productId
        deviceInfo.device_id_list = Array(1) { deviceId }.toList()
        // 3. 获取accessToken
        // 入参：微信开放平台注册的移动应用appId，移动应用appSecret
        val accessTokenResp =
            WmpfDeviceSignUpUtil.getAccessToken("your-app-id", "your-app-secret")
        if (accessTokenResp.errcode == 0) {
            println("access token [${accessTokenResp.access_token}] expires = " + accessTokenResp.expires_in)
            // 4. 添加设备信息到微信后台
            val resp = WmpfDeviceSignUpUtil.addDevicesToWeChatServer(
                accessToken = accessTokenResp.access_token,
                deviceInfo = deviceInfo
            )
            println("addDevicesToWeChatServer resp = [$resp]")
            // 5. 校验结果和签名
            if (resp.errcode == 0 && WmpfDeviceSignUpUtil.verifySignature(
                    productId,
                    deviceId,
                    publicKey,
                    signature
                )
            ) {
                println("success")
            } else {
                println("fail: code = ${resp.errcode}, msg = ${resp.errmsg}")
            }
        } else {
            println("get access token fail code = ${accessTokenResp.errcode}, msg = ${accessTokenResp.errmsg}")
        }
    }
}
```