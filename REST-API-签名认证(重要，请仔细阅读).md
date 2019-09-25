## 简介
目前关于apikey申请和修改，请在“个人中心 - API设置”页面进行相关操作。其中AccessKey为API 访问密钥，SecretKey为用户对请求进行签名的密钥（**仅申请时可见**）。

**重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。**

## 签名认证

### 签名说明
API 请求在通过 internet 传输的过程中极有可能被篡改，为了确保请求未被更改，除公共接口（基础信息，行情数据）外的私有接口均必须使用您的 API Key 做签名认证，以校验参数或参数值在传输途中是否发生了更改。

一个合法的请求由以下几部分组成：

* 方法请求地址 : 即访问服务器地址:www.bw.com，比如:https://www.bw.com/exchange/entrust/controller/website/EntrustController/getEntrustById
* API 访问密钥（**Apiid**) : 您申请的 API Key 中的 Access Key。
* 签名方法（SignatureMethod）:用户计算签名的基于MD5。
* 时间戳（**Timestamp**): 您发出请求的时间 (UTC 时区) (UTC 时区) (UTC 时区) 。如：1569392170954。在查询请求中包含此值有助于防止第三方截取您的请求。
* 必选和可选参数(**Params**): 每个方法都有一组用于定义 API 调用的必需参数和可选参数。可以在每个方法的说明中查看这些参数及其含义。 请一定注意：每个方法自带的参数都需要进行签名运算；
* 签名(**Sign**): 签名计算得出的值，用于确保签名有效和未被篡改。

### 签名步骤：
#### 例:

* 接口描述: 获取订单详情
* 接口URL: /exchange/entrust/controller/website/EntrustController/getEntrustById
* 接口类型: GET
* 接口参数
```
Params= {
   marketId:318,
   entrustId:E658098948790XXX4336
}
```
* 时间戳: 1533179478000
* Apiid: 7eESLc0xXXXXeESLXXX69J
* SecretKey: 87ceba599b6d39a39deb01cf71eacXXXXX12354XX

#### 步骤1---参数处理:
 * 依据接口类型区分:  
    **GET 请求**:  
       &ensp;&ensp;1.请求参数**依据字母顺序排序** :
```
{ entrustId: E658098948790XXX4336, marketId: 318}
```

   &ensp;&ensp;&ensp;&ensp;&ensp;2.请求参数**依据key+value形式进行拼接**, 得到**用于签名部分的参数格式**,如下:  
```
entrustIdE658098948790XXX4336marketId318
```

   &ensp;&ensp;&ensp;&ensp;&ensp;3.请求参数连接到url尾部:  
```
https://www.bw.io/exchange/entrust/controller/website/EntrustController/getEntrustById?entrustId=E658098948790XXX4336&marketId=318
```

   &ensp;&ensp;&ensp;&ensp;**POST 请求**:  
   &ensp;&ensp;&ensp;&ensp;&ensp;1.请求参数**转换成json格式**, 得到**用于签名部分的参数格式**,如下:  
```
'{ entrustId: E658098948790XXX4336, marketId: 318}'
```
#### 步骤2---签名内容拼接:
 * 依据格式:**Apiid+Timestamp+步骤1的处理结果+SecretKey**,得到处理结果,如下:
```
7eESLc0xXXXXeESLXXX69J1533179478000entrustIdE658098948790XXX4336marketId31887ceba599b6d39a39deb01cf71eacXXXXX12354XX
```
#### 步骤3---Md5签名:
 * 用Md5对步骤2的处理结果进行加密签名,得到处理结果,如下:
```
md5(7eESLc0xXXXXeESLXXX69J1533179478000entrustIdE658098948790XXX4336marketId31887ceba599b6d39a39deb01cf71eacXXXXX12354XX)
```

#### 步骤3---设置Sign:
 * 把步骤3的处理结果赋值给Sign,得到结果,如下:
```
Sign=md5(7eESLc0xXXXXeESLXXX69J1533179478000entrustIdE658098948790XXX4336marketId31887ceba599b6d39a39deb01cf71eacXXXXX12354XX)
```
#### 步骤4---设置请求的headers:

```
headers = {
     'Apiid': 7eESLc0xXXXXeESLXXX69J,
     'Timestamp': 1533179478000,
     'Sign': md5(7eESLc0xXXXXeESLXXX69J1533179478000entrustIdE658098948790XXX4336marketId31887ceba599b6d39a39deb01cf71eacXXXXX12354XX),
};
```

#### 步骤5---得到最终的请求:
```
https://www.bw.io/exchange/entrust/controller/website/EntrustController/getEntrustById?entrustId=E658098948790XXX4336&marketId=318
```

