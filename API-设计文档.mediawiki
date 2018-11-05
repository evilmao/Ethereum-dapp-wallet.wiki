# 区块链电子钱包接口API

Base on ethererum blockchain Dapp Wallet **[github](https://github.com/evilmao/Ethereum-dapp-wallet/tree/master/go/src/platform)**




[TOC]




| 日期       | 版本号 | 章节 | 修改内容 | 修改人 |
| ---------- | ------ | ---- | -------- | ------ |
| 2018-06-06 | 1.0    |      | 初稿     | 毛义飞 |

# 1、范围

本规范是哈希码公司提供的基于区块链技术的电子钱包接口API，适用于企业APP和区块链钱包之间进行连接，通过报文交互，处理开户、余额查询等API操作。

# 2、业务流程

#### 开户流程

![img](file:///C:/Users/Dell/AppData/Local/Temp/msohtmlclip1/01/clip_image002.jpg)

1.  用户从APP注册账户

2.  APP携带用户名申请钱包地址

3.  本地获取钱包地址，并保存用户名后返回给APP

4.  APP通知用户注册成功并返回用户钱包地址

#### 充值流程

![img](file:///C:/Users/Dell/AppData/Local/Temp/msohtmlclip1/01/clip_image004.jpg)

1.  用户在交易所向钱包地址充值购买代币（当前Beta版本使用Postman工具手动模拟充值，具体消息参数后续提供）

2.  交易信息上以太链（or私链）

3.  智能合约规定用户账户充值后触发钱包记录充值信息

4.  交易所返回通知用户充值成功

#### 打赏流程

![img](file:///C:/Users/Dell/AppData/Local/Temp/msohtmlclip1/01/clip_image006.jpg)

1.  用户A通过APP打赏用户B；

2.  APP叫交易信息通知钱包；

3.  钱包校验交易是否正确，如果正确跳入4，否则跳入8；

4.  通知APP转账成功；

5.  APP通知用户A操作成功；

6.  APP通知用户B收到打赏；

7.  钱包通知APP转账失败，并携带失败原因码和具体信息，并记录日志；

8.  APP通知用户A操作失败，不进行扣款。 

#### 提现流程

![img](file:///C:/Users/Dell/AppData/Local/Temp/msohtmlclip1/01/clip_image008.png)

 

 

1.  用户A通过平台APP发起提现操作，将钱包地址Add1内的以太币(或Erc20代币)转出外部账户Add2;
2.  App提现信息通知钱包；

3.  钱包校验信息，是否正确，如果正确跳入4，否则跳入8

4.  通知App转账成功

5.  App通知用户A提现成功；

6.  用户A查询外部账户Add2收到转入代币

7.  钱包通知平台App转账失败，并附带失败原因及具体信息，记录日志

8.  App通知用户A提现失败，钱包地址Add1不进行扣款

# 3、报文结构

当前提供基于RESTful的json格式API，使用HTTP协议，后续会支持HTTPS

## 3.1开户接口

### 公共参数

#### 请求地址

| **环境** | **HTTP****请求地址**                 |
| -------- | ------------------------------------ |
| 正式环境 | POST http:// 192.168.0.147:80/wallet |

#### 公共请求参数

| **参数**   | **类型** | **是否必填** | **最大长度** | **描述**                                                     | **示例值**                         |
| ---------- | -------- | ------------ | ------------ | ------------------------------------------------------------ | ---------------------------------- |
| app_id     | String   | 是           | 32           | 应用ID，标识企业名称，预留                                   | 2014072300007148                   |
| method     | String   | 是           | 128          | 接口名称，开户为CreateAccount                                | CreateAccount                      |
| format     | String   | 否           | 40           | 仅支持JSON                                                   | JSON                               |
| charset    | String   | 是           | 10           | 请求使用的编码格式，如utf-8,gbk,gb2312等                     | utf-8                              |
| sign_type  | String   | 是           | 10           | 商户生成签名字符串所使用的签名算法类型，目前支持RSA2和RSA，推荐使用RSA2，当前预留 | RSA2                               |
| sign       | String   | 是           | 344          | 商户请求参数的签名串，当前预留                               | ERITJKEIJKJHKKKKKKKHJEREEEEEEEEEEE |
| timestamp  | String   | 是           | 19           | 发送请求的时间，格式"yyyy-MM-dd   HH:mm:ss"，当前预留        | 2014-07-24 03:07:50                |
| version    | String   | 是           | 3            | 调用的接口版本，固定为：1.0                                  | 1.0                                |
| notify_url | String   | 否           | 256          | 电子钱包服务器主动通知商户服务器里指定的页面http/https路径，预留。 | http://api.test.wallet.net         |

### 请求参数

| **参数** | **类型** | **是否必填** | **最大长度** | **描述**                                                  | **示例值** |
| -------- | -------- | ------------ | ------------ | --------------------------------------------------------- | ---------- |
| username | String   | 必选         | 32           | 需要开户的用户名                                          | Test123    |
| usertype | String   | 必选         | 15           | 用户类型，企业账户或普通账户，取值范围[NORMAL,ENTERPRISE] | NORMAL     |

### 响应参数

| **参数** | **类型** | **是否必填** | **最大长度** | **描述**                       | **示例值**                                 |
| -------- | -------- | ------------ | ------------ | ------------------------------ | ------------------------------------------ |
| code     | String   | 是           | -            | 网关返回码                     | 40004                                      |
| msg      | String   | 是           | -            | 网关返回码描述                 | Business Failed                            |
| sub_code | String   | 否           | -            | 业务返回码                     | USERNAME_REPEAT                            |
| sub_msg  | String   | 否           | -            | 业务返回码描述                 | 开户成功                                   |
| account  | String   | 是           | 42           | 钱包地址                       | 0x99A3417b2FCa03aaF1F36f4bC7e6fdD8639B600f |
| password | String   | 否           | -            | 钱包秘钥，仅企业账户开户时携带 | Test1234                                   |

### 请求示例

`https:// 192.168.0.147:80/wallet?timestamp=2013-01-01 08:08:08&method= CreateAccount&app_id=5174&sign_type=RSA2&sign=ERITJKEIJKJHKKKKKKKHJEREEEEEEEEEEE&version=1.0&charset=GBK`

```json
  {
	“username”:“Test123”,
	“usertype”:“ENTERPRISE”
  }
```



### 响应示例



{

​        "code": "10000",

​        "msg": "Success",

​        "account": "0x99A3417b2FCa03aaF1F36f4bC7e6fdD8639B600f",

​        "password": "Test1234"

} 

## 3.2转账接口

### 公共参数

#### 请求地址



| **环境** | **HTTP****请求地址**                 |
| -------- | ------------------------------------ |
| 正式环境 | POST http:// 192.168.0.147:80/wallet |

#### 公共请求参数

| **参数**   | **类型** | **是否必填** | **最大长度** | **描述**                                                     | **示例值**                         |
| ---------- | -------- | ------------ | ------------ | ------------------------------------------------------------ | ---------------------------------- |
| app_id     | String   | 是           | 32           | 应用ID，标识企业名称，预留                                   | 2014072300007148                   |
| method     | String   | 是           | 128          | 接口名称，转账为TransferAccounts                             | TransferAccounts                   |
| format     | String   | 否           | 40           | 仅支持JSON                                                   | JSON                               |
| charset    | String   | 是           | 10           | 请求使用的编码格式，如utf-8,gbk,gb2312等                     | utf-8                              |
| sign_type  | String   | 是           | 10           | 商户生成签名字符串所使用的签名算法类型，目前支持RSA2和RSA，推荐使用RSA2，当前预留 | RSA2                               |
| sign       | String   | 是           | 344          | 商户请求参数的签名串，当前预留                               | ERITJKEIJKJHKKKKKKKHJEREEEEEEEEEEE |
| timestamp  | String   | 是           | 19           | 发送请求的时间，格式"yyyy-MM-dd   HH:mm:ss"，当前预留        | 2014-07-24 03:07:50                |
| version    | String   | 是           | 3            | 调用的接口版本，固定为：1.0                                  | 1.0                                |
| notify_url | String   | 否           | 256          | 电子钱包服务器主动通知商户服务器里指定的页面http/https路径，预留。 | http://api.test.wallet.net         |

### 请求参数

| **参数**       | **类型** | **是否必填** | **最大长度** | **描述**   | **示例值** |
| -------------- | -------- | ------------ | ------------ | ---------- | ---------- |
| SourceUser     | String   | 必选         | 32           | 源用户名   | Test123    |
| DestUser       | String   | 必选         | 32           | 目的用户名 | Test456    |
| TransferAmount | String   | 必选         | 11           | 转账金额   | 88.88      |

### 响应参数

| **参数** | **类型** | **是否必填** | **最大长度** | **描述**       | **示例值**      |
| -------- | -------- | ------------ | ------------ | -------------- | --------------- |
| code     | String   | 是           | -            | 网关返回码     | 40004           |
| msg      | String   | 是           | -            | 网关返回码描述 | Business Failed |
| sub_code | String   | 否           | -            | 业务返回码     | USERNAME_REPEAT |
| sub_msg  | String   | 否           | -            | 业务返回码描述 | 转账成功        |

### 请求示例

https:// 192.168.0.147:80/wallet?timestamp=2013-01-01 08:08:08&method=TransferAccounts&app_id=5174&sign_type=RSA2&sign=ERITJKEIJKJHKKKKKKKHJEREEEEEEEEEEE&version=1.0&charset=GBK

  {

"SourceUser":"Test123",

"DestUser":"Test456",

"TransferAmount":"88.88"

  }

### 响应示例

{

​        "code": "10000",

​        "msg": "Success"

} 

 

## 3.3余额查询

### 公共参数

#### 请求地址

| **环境** | **HTTP****请求地址**                 |
| -------- | ------------------------------------ |
| 正式环境 | POST http:// 192.168.0.147:80/wallet |

#### 公共请求参数

| **参数**   | **类型** | **是否必填** | **最大长度** | **描述**                                                     | **示例值**                         |
| ---------- | -------- | ------------ | ------------ | ------------------------------------------------------------ | ---------------------------------- |
| app_id     | String   | 是           | 32           | 应用ID，标识企业名称，预留                                   | 2014072300007148                   |
| method     | String   | 是           | 128          | 接口名称，开户为CreateAccount                                | CreateAccount                      |
| format     | String   | 否           | 40           | 仅支持JSON                                                   | JSON                               |
| charset    | String   | 是           | 10           | 请求使用的编码格式，如utf-8,gbk,gb2312等                     | utf-8                              |
| sign_type  | String   | 是           | 10           | 商户生成签名字符串所使用的签名算法类型，目前支持RSA2和RSA，推荐使用RSA2，当前预留 | RSA2                               |
| sign       | String   | 是           | 344          | 商户请求参数的签名串，当前预留                               | ERITJKEIJKJHKKKKKKKHJEREEEEEEEEEEE |
| timestamp  | String   | 是           | 19           | 发送请求的时间，格式"yyyy-MM-dd   HH:mm:ss"，当前预留        | 2014-07-24 03:07:50                |
| version    | String   | 是           | 3            | 调用的接口版本，固定为：1.0                                  | 1.0                                |
| notify_url | String   | 否           | 256          | 电子钱包服务器主动通知商户服务器里指定的页面http/https路径，预留。 | http://api.test.wallet.net         |

### 请求参数

| **参数** | **类型** | **是否必填** | **最大长度** | **描述**                                                  | **示例值** |
| -------- | -------- | ------------ | ------------ | --------------------------------------------------------- | ---------- |
| username | String   | 必选         | 32           | 需要开户的用户名                                          | Test123    |
| usertype | String   | 必选         | 15           | 用户类型，企业账户或普通账户，取值范围[NORMAL,ENTERPRISE] | NORMAL     |

### 响应参数

| **参数**  | **类型** | **是否必填** | **最大长度** | **描述**       | **示例值**      |
| --------- | -------- | ------------ | ------------ | -------------- | --------------- |
| code      | String   | 是           | -            | 网关返回码     | 40004           |
| msg       | String   | 是           | -            | 网关返回码描述 | Business Failed |
| sub_code  | String   | 否           | -            | 业务返回码     | USERNAME_REPEAT |
| sub_msg   | String   | 否           | -            | 业务返回码描述 | 开户成功        |
| balance   | String   | 是           | 变长         | 余额           |                 |
| coin_type | String   | 否           | 变长         | 币种           |                 |

### 请求示例

https:// 192.168.0.147:80/wallet?timestamp=2013-01-01 08:08:08&method= CreateAccount&app_id=5174&sign_type=RSA2&sign=ERITJKEIJKJHKKKKKKKHJEREEEEEEEEEEE&version=1.0&charset=GBK

  {

" username":"Test123",

" usertype":"ENTERPRISE"

  }

### 响应示例

{

​        "code": "10000",

​        "msg": "Success",

​        "balance": "0x99A3417b2FCa03aaF1F36f4bC7e6fdD8639B600f",

​        "type": "ether"

} 

## 3.4提现接口

### 公共参数

#### 请求地址

| **环境** | **HTTP****请求地址**                     |
| -------- | ---------------------------------------- |
| 正式环境 | POST  http:// 192.168.0.191:12306/wallet |

#### 公共请求参数

| **参数**       | **类型**   | **是否必填** | **最大长度** | **描述**                                                     | **示例值**                             |      |      |      |      |      |      |      |
| -------------- | ---------- | ------------ | ------------ | ------------------------------------------------------------ | -------------------------------------- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| **app_id**     | **String** | **是**       | **32**       | **应用ID，标识企业名称，预留**                               | **2014072300007148**                   |      |      |      |      |      |      |      |
| **method**     | **String** | **是**       | **128**      | **接口名称，转账为Withdraw**                                 | **Withdraw**                           |      |      |      |      |      |      |      |
| **format**     | **String** | **否**       | **40**       | **仅支持JSON**                                               | **JSON**                               |      |      |      |      |      |      |      |
| **charset**    | **String** | **是**       | **10**       | **请求使用的编码格式，如utf-8,gbk,gb2312等**                 | **utf-8**                              |      |      |      |      |      |      |      |
| **sign_type**  | **String** | **是**       | **10**       | **商户生成签名字符串所使用的签名算法类型，目前支持RSA2和RSA，推荐使用RSA2，当前预留** | **RSA2**                               |      |      |      |      |      |      |      |
| **sign**       | **String** | **是**       | **344**      | **商户请求参数的签名串，当前预留**                           | **ERITJKEIJKJHKKKKKKKHJEREEEEEEEEEEE** |      |      |      |      |      |      |      |
| **version**    | **String** | **是**       | **3**        | **调用的接口版本**                                           | **1.0**                                |      |      |      |      |      |      |      |
| **notify_url** | **String** | **否**       | **256**      | **电子钱包服务器主动通知商户服务器里指定的页面http/https路径，预留。** | **http://api.test.wallet.net**         |      |      |      |      |      |      |      |
|                |            |              |              |                                                              |                                        |      |      |      |      |      |      |      |
|                |            |              |              |                                                              |                                        |      |      |      |      |      |      |      |

 

### 请求参数

| **参数**        | **类型** | **是否必填** | **最大长度** | **描述**                    | **示例值**                                 |
| --------------- | -------- | ------------ | ------------ | --------------------------- | ------------------------------------------ |
| SourceUser      | String   | 是           | -32          | 钱包地址对应用户名          | Haxima000                                  |
| ExternalAccount | String   | 是           | -64          | 外部账户地址                | 0x3368fFE997fF5980b3fb806AA7b17ECa127b4665 |
| TransferAmount  | String   | 是           | 11           | 转账金额                    | 11234                                      |
| timestamp       | String   | 是           | 19           | 请求时间yyyy-MM-dd HH:mm:ss | 2014-07-24 03:07:50                        |



### 响应参数

| **参数** | **类型** | **是否必填** | **最大长度** | **描述**       | **示例值**      |
| -------- | -------- | ------------ | ------------ | -------------- | --------------- |
| code     | String   | 是           | -            | 网关返回码     | 20000           |
| msg      | String   | 是           | -            | 网关返回码描述 | Business Failed |
| sub_code | String   | 否           | -            | 业务返回码     | USERNAME_REPEAT |
| sub_msg  | String   | 否           | -            | 业务返回码描述 | 提现成功        |

 

### 请求示例

https://192.168.0.191:12306/wallet?&method=Withdraw

{ "SourceUser":"Test123",
  "ExternalAccount":"0x3368fFE997fF5980b3fb806AA7b17ECa127b4665”,
  "TransferAmount":"88.88",
  “timestamp”: 2014-07-24 03:07:50
 }

### 响应示例

**{**

​        **"code"****:** **"20005"****,**

​        **"msg"****:** **"****Success****"****,**

**}**  

## 4、报文错误码

### 4.1网关错误码

| **code****（返回码）** | **msg****（返回码描述）**                                    | **sub_code****（明细返回码）** | **sub_msg****（明细返回码描述）**  | **解决方案** |
| ---------------------- | ------------------------------------------------------------ | ------------------------------ | ---------------------------------- | ------------ |
| 10000                  | 接口调用成功，调用结果请参考具体的API文档所对应的业务返回参数 |                                |                                    |              |
| 20000                  | 服务不可用                                                   | unknow-error                   | 服务暂不可用（网关自身的未知错误） | 稍后重试     |

 

### 4.2业务错误码

| **错误码**        | **错误描述** | **解决方案**                               |
| ----------------- | ------------ | ------------------------------------------ |
| USERNAME_REPEAT   | 用户已存在   | 检查需要开户的用户名，不能与已开户用户重复 |
| INVALID_PARAMETER | 参数无效     | 检查请求参数，修改后重新发起请求           |

 