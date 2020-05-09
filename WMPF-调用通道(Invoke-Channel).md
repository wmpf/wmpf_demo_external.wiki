> 1.0.1及以上版本支持，版本过低请[更新](https://github.com/wmpf/wmpf_demo_external/releases)

demo代码见PR[#57](https://github.com/wmpf/wmpf_demo_external/pull/57/files)

# 前端部分
## wmpf.Channel.invoke(Object object)
触发 第三方服务 指令。

### 参数

#### Object object

| 属性 | 类型 | 默认值 | 必填 | 说明 | 
| ---- | ---- | ------ | -------- | ---- |
| command   | String | | 是  | 小程序经wmpf透传给第三方app的指令名    | 
| data      | Object | | 否  | 小程序经wmpf透传给第三方app的指令参数  | 
| success | function |  | 否 | 接口调用成功的回调函数 |  
| fail | function |  | 否 | 接口调用失败的回调函数 |  
| complete | function |  | 否 | 接口调用结束的回调函数（调用成功、失败都会执行） |  

### 示例代码
```js
  wmpf.Channel.invoke({
    command: 'test',
    success: function(res) {
      console.log(res)
    }
  })
```

## wmpf.Channel.invokeSync(Object object)
触发 第三方服务 指令, 同步版本。

### 参数

#### Object object

| 属性 | 类型 | 默认值 | 必填 | 说明 |
| ---- | ---- | ------ | -------- | ---- |
| command   | String | | 是  | 小程序经wmpf透传给第三方app的指令名    | 
| data      | Object | | 否  | 小程序经wmpf透传给第三方app的指令参数  | 

### 示例代码
```js
  try {
    const res = invokeSync({
      command: 'test'
    })
    console.log(res)
  } catch (e) {}
```

## wmpf.Channel.registerEvent(Object object)
注册 第三方服务 事件。

### 参数

#### Object object

| 属性 | 类型 | 默认值 | 必填 | 说明 |
| ---- | ---- | ------ | -------- | ---- |
| event | string |  | 是 | 需要注册的事件名 |
| success | function |  | 否 | 接口调用成功的回调函数 |
| fail | function |  | 否 | 接口调用失败的回调函数 |
| complete | function |  | 否 | 接口调用结束的回调函数（调用成功、失败都会执行） |

### 示例代码

```js
wmpf.Channel.registerEvent({
  event: 'test',
  success(res) {
    console.log(res)
  }
})
```

## wmpf.Channel.unregisterEvent(Object object)
注销已注册的 第三方服务 事件。

### 参数

#### Object object

| 属性 | 类型 | 默认值 | 必填 | 说明 |
| ---- | ---- | ------ | -------- | ---- |
| event | string |  | 是 | 需要注销的事件名 |
| success | function |  | 否 | 接口调用成功的回调函数 |
| fail | function |  | 否 | 接口调用失败的回调函数 |
| complete | function |  | 否 | 接口调用结束的回调函数（调用成功、失败都会执行） |

### 示例代码

```js
wmpf.Channel.unregisterEvent({
  event: 'test',
  success(res) {
    console.log(res)
  }
})
```

## wmpf.Channel.on(string event, function callback)
监听已注册过的 第三方服务 事件

### 参数

#### Object object

| 属性 | 类型 | 默认值 | 必填 | 说明 |
| ---- | ---- | ------ | -------- | ---- |
| event | string |  | 是 | 需要监听的事件名 |
| callback | function |  | 是 | 回调函数 |


### 示例代码

```js
wmpf.Channel.on('test', callback)
```

## wmpf.Channel.off(string event, function callback)
取消监听 第三方服务 事件

### 参数

#### Object object

| 属性 | 类型 | 默认值 | 必填 | 说明 |
| ---- | ---- | ------ | -------- | ---- |
| event | string |  | 是 | 需要取消监听的事件名 |
| callback | function |  | 是 | on时传入的callback |


### 示例代码

```js
wmpf.Channel.on('test', callback)
wmpf.Channel.off('test', callback)
```

# wmpf-cli部分
wmpf客户端与wmpf-cli客户端使用ContentProvider进行数据交互。
uri:"content://com.tencent.wmpf.cli.provider/invokeChannel" 用于调用返回。
uri:"content://com.tencent.wmpf.cli.provider/invokeChannelEvent" 用于监听回调。

## wmpf.Channel.invoke封装
### 调用流程
![流程图](./wmpf_invokeChannel_invoke.png)
- 注1: wmpf在整个流程中的角色是透传小程序的入参和客户端的返回参数给小程序，故各字段名及含义需由小程序开发者和wmpf-cli开发者协定
- 注2: wmpf每次调用都会生成唯一的\_\_invoke_id\_\_并插入到传给wmpf-cli的ContentValues中，作为调用唯一标识
- 注3: wmpf-cli需要通过insert "content://com.tencent.wmpf.comm.provider/callbackInvokeChannel"来通知回调

### 传入参数(wmpf-cli视角,通过ContentValues传递)
| 参数                 | 类型   | 必填  | 说明                                            |
|---------------------|--------|------|-------------------------------------------------|
| \_\_invoke_id\_\_   | string | 是   | 调用id，用于后续获取对应的返回数据，每次调用的id都不一样 |
| command             | String | 是   | 小程序经wmpf透传给第三方app的指令名                  |
| data                | String | 否   | 小程序经wmpf透传给第三方app的指令参数                |

### 返回参数(wmpf-cli视角,通过insert操作通知及ContentValues传递)
| 参数                 | 类型   | 必填  | 说明                              |
|---------------------|--------|------|-----------------------------------|
| \_\_invoke_id\_\_   | string | 是   | 调用id，作为通知回调的凭据            |
| command             | String | 是   | 小程序经wmpf透传给第三方app的指令名    |
| data                | String | 否   | 小程序经wmpf透传给第三方app的指令参数  |


## wmpf.Channel.invokeSync封装
使用call操作完成同步调用。
### 调用流程
![流程图](./wmpf_invokeChannel_invokeSync.png)

### 传入参数(wmpf-cli视角,command对应call方法的“method”字段, data对应call方法的“arg”字段)
| 参数                 | 类型   | 必填  | 说明                                            |
|---------------------|--------|------|------------------------------------------------|
| command             | String | 是   | 小程序经wmpf透传给第三方app的指令名                 |
| data                | String | 否   | 小程序经wmpf透传给第三方app的指令参数               |

### 返回参数(wmpf-cli视角,通过Bundle返回)
| 参数       | 类型   | 必填 | 说明                                   |
|-----------|--------|------|--------------------------------------|
| data      | String | 否   | 第三方app经wmpf透传给小程序的调用返回结果  |


## wmpf.Channel.registerEvent封装
### 调用流程
![流程图](./wmpf_invokeChannel_on.png)
- 注1: wmpf在整个流程中的角色是透传小程序的入参和客户端的返回参数给小程序，故各字段名及含义需由小程序开发者和wmpf-cli开发者协定
- 注2: wmpf每次调用都会生成唯一的\_\_event_id\_\_并插入到传给wmpf-cli的ContentValues中，作为回调的凭据
- 注3: wmpf-cli需要通过insert "content://com.tencent.wmpf.comm.provider/notifyInvokeChannelEvent"来通知回调

### 传入参数(wmpf-cli视角,通过ContentValues传递)
| 参数                | 类型    | 必填 | 说明                      |
|--------------------|--------|------|--------------------------|
| \_\_event_id\_\_   | string | 是   |调用id，作为后续通知回调的凭据 |
| event              | string | 是   | 事件名                    |

### 回调参数(wmpf-cli视角,通过insert操作通知及ContentValues传递)
| 参数                | 类型    | 必填 | 说明                          |
|--------------------|--------|------|-------------------------------|
| \_\_event_id\_\_   | string | 是   |调用id，作为通知回调的凭据         |
| event              | string | 是   | 事件名                         |
| data               | String | 否   | 第三方app经wmpf透传到小程序的数据 |


## wmpf.Channel.unregisterEvent封装
### 调用流程
![流程图](./wmpf_invokeChannel_off.png)
- 注1: 与registerEvent为反逻辑，通过delete操作通知wmpf-cli客户端，意义在于通知wmpf-cli客户端释放逻辑。

### 传入参数(wmpf-cli视角,通过selectionArgs传递)
| 参数                | 类型    | 必填 | 说明                                                 |
|--------------------|--------|------|-----------------------------------------------------|
| \_\_event_id\_\_   | string | 是   |调用id，与registerEvent传的为同一个id，用于wmpf-cli校验unregisterEvent调用是否合法 |
| event              | string | 是   | 事件名                    |
