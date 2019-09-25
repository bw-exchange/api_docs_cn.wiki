目前关于apikey申请和修改，请在“个人中心 - API设置”页面进行相关操作。其中AccessKey为API 访问密钥，SecretKey为用户对请求进行签名的密钥（**仅申请时可见**）。

**重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。**

## 签名认证

### 签名说明
API 请求在通过 internet 传输的过程中极有可能被篡改，为了确保请求未被更改，除公共接口（基础信息，行情数据）外的私有接口均必须使用您的 API Key 做签名认证，以校验参数或参数值在传输途中是否发生了更改。

一个合法的请求由以下几部分组成：

* 方法请求地址：即访问服务器地址 www.bw.com，比如 https://www.bw.com/exchange/entrust/controller/website/EntrustController/getEntrustById
* API 访问密钥（AccessKeyId）：您申请的 API Key 中的 Access Key。
* 签名方法（SignatureMethod）：用户计算签名的基于MD5。
* 时间戳（Timestamp）：您发出请求的时间 (UTC 时区) (UTC 时区) (UTC 时区) 。如：2017-05-11T16:22:06。在查询请求中包含此值有助于防止第三方截取您的请求。
* 必选和可选参数：每个方法都有一组用于定义 API 调用的必需参数和可选参数。可以在每个方法的说明中查看这些参数及其含义。 请一定注意：对于 GET 请求，每个方法自带的参数都需要进行签名运算； 对于 POST 请求，每个方法自带的参数不进行签名认证，即 POST 请求中需要进行签名运算的只有 AccessKeyId、SignatureMethod、SignatureVersion、Timestamp 四个参数，其它参数放在 body 中。
* 签名：签名计算得出的值，用于确保签名有效和未被篡改。
### 签名步骤：

1. 规范要计算签名的请求 因为使用 md5 进行签名计算时，使用不同内容计算得到的结果会完全不同。所以在进行签名计算前，请先对请求进行规范化处理。
2. 将签名结果，以及相关签名原文参数

下面以查询某订单详情请求为例进行说明


```
 接口地址：https://bw.io//exchange/entrust/controller/website/EntrustController/getEntrustById
 参数规则：key=value，
 参数内容：marketId=318,entrustId=E658098948790XXX4336
```
2. 依据拼接规则，拼接参数。
    #### 参数拼接结果
```
entrustIdE658098948790XXX4336marketId318
```
3. 组合签名内容,进行md5 加密,Signature=md5(Apiid+Timestamp+参数拼接内容+ SecretKey)

```
Signature=md5(7eESLc0xXXXXeESLXXX69J1533179478000entrustIdE658098948790XXX4336marketId31887ceba599b6d39a39deb01cf71eacXXXXX12354XX)
```
4. 把Signature 放入header 中；请求的header 内容如下

|参数名|value|
|------|-----|
|Apiid|7eESLc0xXXXXeESLXXX69J|
|Timestamp|1533179478000|
|Sign|md5(7eESLc0xXXXXeESLXXX69J1533179478000entrustIdE658098948790XXX4336marketId31887ceba599b6d39a39deb01cf71eacXXXXX12354XX)|

## 合法请求结构

基于安全考虑，除行情API 外的 API 请求都必须进行签名运算。一个合法的请求由以下几部分组成：

* 方法请求地址 即访问服务器地址：https://www.bw.io/

* API 访问密钥（Apiid） 您申请的 APIKEY 中的AccessKey

* 时间戳（Timestamp） 您发出请求的时间 (UTC 时区) (UTC 时区) (UTC 时区) 。在查询请求中包含此值有助于防止第三方截取您的请求。如：2017-05-11T16:22:06。再次强调是 (UTC 时区) 。


* 请求参数拼接。参数拼串内容规则，有三种;
  * 只有header参数的为空字符串""，
  * body json格式的参数为body参数的json字符串格式，
  * key-value以及get形式的参数,内容拼串为:**所有参数按key值首字母排序**后再按key1+value1+key2+value2...的形式拼串，

如下表格

  |规则|参数格式|参数例子|拼接结果|
  |----|-------|------|--------------|
  |1|参数为空|||
  |2|json|{"marketId":"318","price":1529,"amount":13.313,"rangeType":0,"type":1}|{"marketId":"318","price":1529,"amount":13.313,"rangeType":0,"type":1}|
  |3|key=value|marketId=318,entrustId=E658098948790XXX4336|entrustIdE658098948790XXX4336marketId318|


* 加密算法（SignatureMethod） 用户加密参数所使用的方法，此处使用 md5,签名后将 Apiid、Timestamp、Sign放入到请求header中，注意首字母大写，后面全小写;

* 签名 签名计算得出的值，用于确保签名有效和未被篡改。

例：
```
 接口地址：https://bw.io/exchange/entrust/controller/website/EntrustController/getEntrustById
 参数规则：key=value
 参数内容：marketId=318,entrustId=E658098948790XXX4336
 Apiid:7eESLc0xXXXXeESLXXX69J
 Timestamp:1533179478000
 SecretKey:87ceba599b6d39a39deb01cf71eacXXXXX12354XX
```


最终，发送到服务器的 API 请求应该为：

https://www.bw.io/exchange/entrust/controller/website/EntrustController/getEntrustById?entrustId=E658098948790XXX4336&marketId=318
