[sh文件地址](https://github.com/wmpf/wmpf_demo_external/blob/master/assets/mmiot_ecdsa_sign.sh)

### 硬件注册步骤

#### 1. 运行工具生成公私钥
a.公私钥生成方法:
用法：`sudo bash ./mmiot_ecdsa_sign.sh gen_ecdsa_key prikey_filepath pubkey_filepath`

例：为相框生成一对签名公私钥
![Alt text](./image/device_1.png)

可看到，执行工具成功后，终端输出gen_ecdsa_key succ prikey_path:prikey_filepaht pubkey_path:pubkey_filepath，且在对应目录已生成两个文件，分别保存公钥与私钥

b.注册公钥：

例：将前述pubkey_filepath公钥文件上传到[wecooper平台](https://wecooper.weixin.qq.com/biz/index.xhtml#/cooperation/?_k=bs0n0b)并获得KeyVersion

需要上传的公钥格式如下：

```base
-----BEGIN PUBLIC KEY-----
<BASE64 ENCODED DATA>
-----END PUBLIC KEY-----
```

![Alt text](./image/upload_key.png)

#### 2. 提供设备唯一DeviceID，通过[后台API接口](https://developers.weixin.qq.com/doc/oplatform/Miniprogram_Frame/deviceId.html)，在微信后台注册

这一步之前需要确认已经将hostAppId上传到[wecooper-功能-绑定小程序-AppId](https://wecooper.weixin.qq.com)，否则会报错
![Alt text](./image/http_req.png)

例：调用接口的HTTP Request

#### 3. 运行工具，输入私钥，生成签名字符串Signature
调用mmiot_ecdsa_sign工具，输入私钥文件，生成每个设备的签名Signature。
用法：`sudo bash ./mmiot_ecdsa_sign.sh gen_ecdsa_sign ProductId my_deivice_id prikey_filepath sign_filepath`

`sign_filepath`是你想要输出Signature的路径，比如`/Users/mine/Desktop/sign/sign_file`，注意路径是输出到文件，而不是文件夹

例：为微信相框DeviceId为my_deivice_id的设备生成签名
![Alt text](./image/3.png)

验证签名是否正确
用法：sudo bash ./mmiot_ecdsa_sign.sh verify_ecdsa_sign ProductId my_device_id pubkey_filepath sign_filepath
![Alt text](./image/4.png)

可看到，执行工具后，终端输出：gen_ecdsa_sign succ sign_file_path:sign_filepath， 且在对应路径下生成了该设备的签名文件。

注：

脚本基于openssl命令行，要求执行机器环境已安装openssl，建议是linux环境下使用
