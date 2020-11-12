## 硬件接口

- [打印机](#printer)
- [设备SN码](#getDeviceSerialNumber)

### printer

传递文本内容到设备打印机服务

**下面的参数只是示例，JSON会被透传到WMPF Client，供开发者使用，JSON内容与字段不做格式要求，示例仅提供建议与参考**

#### 调用参数

| 参数  | 类型           | 说明 |
| ---- | -------------- | -------- |
| type | string         | 打印类型 base_string, ext_string, both_side,barcode,qrcode,image |
| content | string | 打印的内容: both_side类型时为json string {"left","text on the left","right":"text on the right"}。image类型时为图片的base64编码 |
| style | object | 字体样式 |
|barCodeOption|object|qrcode设定|
|imageOption|object|图片类型设定。宽度如超出打印纸的宽度，打印不会完整|

##### style

| 参数  | 类型           | 说明 |
| ---- | -------------- | -------- |
| fontSize | int        | 文字大小 |
| align | string | 文字位置，可选值: left/center/right. 不传值默认为center |
| bold | int  | 是否加粗，int型：0否，1是.不传值默认为0 |
| italic | int  | 是否斜体，int型：0否，1是.不传值默认为0 |
| underline | int | 是否下划线，int型：0否，1是.不传值默认为0。ext_string, both_side类型适用 |
| leftOffset | int |  左侧偏移，int型：不传值默认为0。ext_string类型适用|
| letterWidth | float | 字母宽度，float型：不传值默认为0。ext_string类型适用 |
| lineSpacing | float | //行间距，float型：不传值默认为1.0。ext_string, both_side类型适用 |
|font|string| //字体，可选值：default/default_bold/monospace/serif/sans_serif。不传值默认为default。ext_string, both_side类型适用|

##### barCodeOption

| 参数  | 类型           | 说明 |
| ---- | -------------- | -------- |
| width | int        | 宽度，int类型。不传值默认为400 |

##### imageOption

| 参数  | 类型           | 说明 |
| ---- | -------------- | -------- |
| width | int        | 宽度，int类型 |
| height | int        | 高度，int类型 |
|align|string|图片位置，可选值: left/center/right. 不传值默认为center|
|offset|int|偏移值，int类型。不传值默认为0|


#### WMPF Client侧接收
##### 示例代码

```javascrip
wmpf.printer({
      data: [ //data中的所有信息将会透传至业务方，对应到Intent Extra Data中的raw_data数据	
        {
          "type": "base_string",
          "content": "XXXX信息技术有限公司",
          "style": {
            "fontSize": 30,
            "bold": 1
          }

        },
        {
          "type": "base_string",
          "content": "顾客信息",
          "style": {
            "fontSize": 25,
            "bold": 1
          }

        },
        {
          "type": "both_side",
          "content": {
            "left": "顾客姓名",
            "right": "Kommi"
          },
          "style": {
            "fontSize": 20,
            "bold": 0
          }

        },
        {
          "type": "base_string",
          "content": "其他信息",
          "style": {
            "fontSize": 25,
            "bold": 1
          }

        },
        {
          "type": "both_side",
          "content": {
            "left": "核销门店",
            "right": "为你客407国道店"
          },
          "style": {
            "fontSize": 20,
            "bold": 0
          }

        },
        {
          "type": "both_side",
          "content": {
            "left": "核销码",
            "right": "5665470281092409"
          },
          "style": {
            "fontSize": 20,
            "bold": 0
          }

        },
        {
          "type": "barcode",
          "content": "5665470281092409",
          "barCodeOption": {
            "barWidth": "normal",
          }

        }

      ]
    })
```


#### 返回参数

| 参数    | 类型           | 说明 |
| ------ | -------------- | -------- |
| errMsg | 成功: ok, 错误：fail |
| errCode | 失败时有效，透传打印机服务的返回值 |


### getDeviceSerialNumber
异步返回

#### 调用参数

无

#### 返回参数

| 参数    | 类型           | 说明 |
| ------ | -------------- | -------- |
| errMsg | 成功: ok, 错误：fail |
| serialNumber | string |sn码|

#### 示例代码

```js
wmpf.getDeviceSerialNumber({
    success: function(res) {
        console.log(res.serialNumber)
    },
    fail: function(res) {
        console.log(JSON.stringify(res))
    }
})
```

### getDeviceSerialNumberSync
同步返回

#### 调用参数

无

#### 返回参数

| 参数    | 类型           | 说明 |
| ------ | -------------- | -------- |
| serialNumber | string | sn码,失败时接口会throw error |

#### 示例代码

```js
try {
    let res = wmpf.getDeviceSerialNumberSync()
    console.log(res.serialNumber)
} catch (e) {
    console.log(e)
}
```Z