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
* 时间戳（**Timestamp**): 您发出请求的时间 (UTC 时区) (UTC 时区) (UTC 时区) ,长度为13位的毫秒值。如：1569392170954。在查询请求中包含此值有助于防止第三方截取您的请求。
* 必选和可选参数(**Params**): 每个方法都有一组用于定义 API 调用的必需参数和可选参数。可以在每个方法的说明中查看这些参数及其含义。 请一定注意：每个方法自带的参数都需要进行签名运算；
* 签名(**Sign**): 签名计算得出的值，用于确保签名有效和未被篡改。

### 签名步骤：
* [可参考nodejsDemo 示例](https://github.com/bw-exchange/api_docs_cn/blob/master/nodejsDemo/restApiDemo.js)
#### GET请求示例:

* 接口描述: 获取订单详情
* 接口URL: /exchange/entrust/controller/website/EntrustController/getEntrustById
* 接口类型: GET
* 接口参数
```
params = {
   marketId:318,
   entrustId:E658098948790XXX4336
}
```
* timestamp: 1533179478000
* apiId: 7eESLc0xXXXXeESLXXX69J
* secretKey: 87ceba599b6d39a39deb01cf71eacXXXXX12354XX

#### 步骤:
1. 按照ASCII码的顺序对参数名进行排序,得到结果如下：
```
params = { entrustId: E658098948790XXX4336, marketId: 318}
```

2. 将排序后的params**依据key+value形式进行拼接**, 得到**用于参数的签名原文**,如下:  
```
content = entrustIdE658098948790XXX4336marketId318
```
3. 获取完整的签名原文，格式**apiId+timestamp+content+secretKey** 如下：
```
payload = 7eESLc0xXXXXeESLXXX69J1533179478000entrustIdE658098948790XXX4336marketId31887ceba599b6d39a39deb01cf71eacXXXXX12354XX
```
4. 将payload进行**Md5加密签名**, 得到签名结果, 如下:
```
signature = md5(payload)
```
5.  发起请求
* 设置请求头header: 如下
```
headers = {
     'Apiid': 7eESLc0xXXXXeESLXXX69J, //apiId
     'Timestamp': 1533179478000,      //timestamp
     'Sign': signature
};
```
* 请求
```
//以下是伪代码
url = https://www.bw.com/exchange/entrust/controller/website/EntrustController/getEntrustById?entrustId=E658098948790XXX4336&marketId=318
httpObject.request('url': url, 'method': 'GET', 'body': NULL, 'headers': headers);
```



#### POST请求示例:
* 接口描述: 下单
* 接口URL: /exchange/entrust/controller/website/EntrustController/addEntrust
* 接口类型: POST
* 接口参数
```
params = {
    "marketId":"318",
    "price":1025,
    "amount":10,
    "rangeType":0,
    "type":1
}
```
* timestamp: 1533179478000
* apiId: 7eESLc0xXXXXeESLXXX69J
* secretKey: 87ceba599b6d39a39deb01cf71eacXXXXX12354XX

#### 步骤:
1. 将params 参数对象,转换为**json字符串格式**,得到**用于签名的参数的签名原文**, 如下：
```
content = '{"marketId":"318","price":1025,"amount":10,"rangeType":0,"type":1}'
```
2. 获取完整的签名原文，格式**apiId+timestamp+content+secretKey** 如下：
```
payload = 7eESLc0xXXXXeESLXXX69J1533179478000{"marketId":"318","price":1025,"amount":10,"rangeType":0,"type":1}87ceba599b6d39a39deb01cf71eacXXXXX12354XX
```
3. 将payload进行**Md5加密签名**, 得到签名结果, 如下:
```
signature = md5(payload)
```
4. 发起请求
* 设置请求头header: 如下
```
headers = {
     'Apiid': 7eESLc0xXXXXeESLXXX69J,//apiId
     'Timestamp': 1533179478000,     //timestamp
     'Sign': signature
};
```
* 请求
```
//以下是伪代码,
url = https://www.bw.com/exchange/entrust/controller/website/EntrustController/addEntrust
httpObject.request('url': url, 'method': 'POST', 'body': content, 'headers': headers);
```
