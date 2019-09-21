# API Reference

#### 签名规则，请详细看[签名规则说明文档]()

symbol 规则：
基础币种+计价币种。如BTC/USDT，symbol为btc_usdt；ETH/BTC， symbol为eth_btc。以此类推

接口列表

|接口数据类型	|请求方法	|类型|参数格式	|描述	|需要验签|
|---------------|---------------|----|---|--------|----------|
|市场行情|/api/data/v1/klines|GET||k 线|N|
|市场行情|/api/data/v1/tickers|GET||市场深度行情（单个symbol）|N|
|市场行情|/api/data/v1/trades|GET||单个symbol最新成交记录|N|
|市场行情|/api/data/v1/entrusts|GET||市场深度行情（单个symbol）|N|
|交易品种信息|/exchange/config/controller/website/marketcontroller/getByWebId|POST/GET||获取市场列表|N|
|交易品种信息|/exchange/config/controller/website/currencycontroller/getCurrencyList|POST||获取币种列表|N|
|账户信息|/exchange/user/controller/website/usercontroller/getuserinfo|POST||获取用户信息|Y|
|账户信息|/exchange/fund/controller/website/fundcontroller/findbypage|POST|json|获取用户信息|Y|
|交易|/exchange/entrust/controller/website/EntrustController/addEntrust|POST|json|下单|Y|
|交易|/exchange/entrust/controller/website/EntrustController/cancelEntrust|POST|json|按order-id撤销一个订单|Y|
|交易|/exchange/entrust/controller/website/EntrustController/addEntrust|POST|json|下单|Y|
|交易|/exchange/entrust/controller/website/EntrustController/getUserEntrustRecordFromCacheWithPage|GET|key=value|查询用户当前未成交订单(分页查询)|Y|
|交易|/exchange/entrust/controller/website/EntrustController/getUserEntrustRecordFromCache|GET|key=value|查询用户当前未成交订单（up to 20）|Y|
|交易|/exchange/entrust/controller/website/EntrustController/getUserEntrustList|GET|json|分页查询历史委托委托（只查询已经成交和已经取消的委托记录）|Y|
|交易| /exchange/entrust/controller/website/EntrustController/getEntrustById|GET|key=value|根据order-id查询订单详情|Y|
|充提币|/exchange/fund/controller/website/fundcontroller/getPayinAddress|POST|json|获取充币地址|Y|
|充提币|exchange/fund/controller/website/fundcontroller/getPayinCoinRecord|POST|json|查询充币记录|Y|
|充提币|/exchange/fund/controller/website/fundwebsitecontroller/getpayoutcoinrecord|GET|key=value|查询提币记录|Y|
|充提币|/exchange/fund/controller/website/fundwebsitecontroller/getwithdrawaddress|GET|key=value|根据order-id查询订单详情|Y|


## 响应数据:

|参数名称|	是否必须	|数据类型|	描述|	取值范围|
|---------------|---------------|-------|-------|-------|
|datas|true|Array|返回的K线数据集合||
|resMsg|true|Obeject|返回的结果信息||
|resMsg.code|true|string|返回码||
|resMsg.message|true|string|返回结果的信息描述||
|resMsg.method|false|string|||


## 市场行情

### GET /api/data/v1/klines 获取K线数据

请求参数:

|参数名称	|是否必须	|类型	|描述	|默认值	|取值范围|
|---------------|---------------|-------|-------|-------|-------|
|marketId       |true          |int    |市场id，和市场名传一个即可|||
| marketName    |false          |string    |市场名，和市场id传一个即可|||
| type       |true          |string    |K线类型，||1M，5M，15M，30M，1H，1D，1W|
| dataSize       |false          |int    |数据量，最多为500||0<=dataSize<=500|

例：
```
https://www.bw.io/api/data/v1/klines?marketId=318&type=1M
```

response 结构解析：

```
{
    "datas": [
        [
            "K",  //dataType
            "318",  //marketId
            "eth_qc",  //symbol
            "1569048600",  //timestamp
            "1533.34",  //open
            "1533.34",  //high
            "1533.34",  //low
            "1533.34",  //close
            "0.016",  //volume
            "0",  //change
            "1",  //美元汇率
            "1M",  //Kline type
            "false",  // is transfered
            "24.53"  //成交额
        ],
        [
            "K",
            "318",
            "eth_qc",
            "1569048360",
            "1534.32",
            "1534.79",
            "1533.53",
            "1533.74",
            "0.125",
            "-0.0378",
            "1",
            "1M",
            "false",
            "191.76"
        ]
// more kline data here
    ],
    "resMsg": {
        "code": "1",
        "method": null,
        "message": "success !"
    }
}
```


### GET /api/data/v1/tickers 获取单个币种的市场行情

请求参数:

|参数名称	|是否必须	|类型	|描述	|默认值	|取值范围|
|---------------|---------------|-------|-------|-------|-------|
|marketId       |true          |int    |市场id，和市场名传一个即可|||
| marketName    |false          |string    |市场名，和市场id传一个即可|||

例：
```
https://www.bw.io/api/data/v1/ticker?marketId=318
```

response 结构解析：

```
{
    "datas": [
        "318",  //marketId
        "1536.26",  //last price
        "1559.18",  //high
        "1503.49",  //low
        "13189.778",  //24h volume
        "-0.02",  // 24h changes
        "[[1, 1539.86], [2, 1537.77], [3, 1532.82], [4, 1541.81], [5, 1533.95], [6, 1536.26]]",  //6小时收盘价列表
        "1532.3",  //buy1
        "1539.9",  //sell1
        "20182438.2354"  // 24h 成交额, 即 sum(每一笔成交价 * 该笔的成交量)
    ],
    "resMsg": {
        "message": "success !",
        "method": null,
        "code": "1"
    }
}
```


### GET /api/data/v1/trades 单个symbol最新成交记录

请求参数:

|参数名称	|是否必须	|类型	|描述	|默认值	|取值范围|
|---------------|---------------|-------|-------|-------|-------|
| marketId      |true          |int    |市场id，和市场名传一个即可|||
| marketName    |false          |string    |市场名，和市场id传一个即可|||
| dataSize       |false          |int    |数据量，最多为20||0<=dataSize<=20|

例：
```
https://www.bw.io/api/data/v1/trades?marketId=318&dataSize=2
```

response 结构解析：

```
{
    "datas": [
        [
            "T",  // dataType
            "318",  //marketId
            "1569049934",  //timestamp
            "ETH_QC",  //symbol
            "ask",  //type,ask:sell,bid:buy
            "1535.77",  //price
            "0.024"  //amount
        ],
        [
            "T",
            "318",
            "1569049920",
            "ETH_QC",
            "ask",
            "1535.47",
            "0.012"
        ]
    ],
    "resMsg": {
        "code": "1",
        "method": null,
        "message": "success !"
    }
}
```


### GET /api/data/v1/entrusts 市场深度行情（单个symbol）

请求参数:

|参数名称	|是否必须	|类型	|描述	|默认值	|取值范围|
|---------------|---------------|-------|-------|-------|-------|
| marketId      |true          |int    |市场id，和市场名传一个即可|||
| marketName    |false          |string    |市场名，和市场id传一个即可|||
| dataSize       |false          |int    |数据量，最多为50||0<=dataSize<=50|

例：
```
https://www.bw.io/api/data/v1/entrusts?marketId=318&dataSize=2
```

response 结构解析：

```
{
    "datas": {
        "asks": [  //type,asks:sell,bids:buy
            [
                "1538.38",  //price
                "0.217"  //amout
            ],
            [
                "1538.06",
                "0.239"
            ]
        ],
        "bids": [  //type,asks:sell,bids:buy
            [
                "1528.81",  //price
                "0.255"  //amount
            ],
            [
                "1528.73",
                "5.981"
            ]
        ],
        "timestamp": "1569050024"
    },
    "resMsg": {
        "message": "success !",
        "method": null,
        "code": "1"
    }
}
```

## 交易品种信息


### GET /exchange/config/controller/website/marketcontroller/getByWebId 获取市场列表


例：
```
https://www.bw.io/exchange/config/controller/website/marketcontroller/getByWebId
```

response 结构解析：

```
{
    "datas": [
        {
            "marketId": "291",  //marketId
            "webId": "102",  //站点id
            "serverId": "entrust_bw_23",  //服务id
            "name": "eos_usdt",  //symbol
            "leverType": "1",  //type,1:spot,2:margin,// 交易类型，1:现货，2:杠杆
            "buyerCurrencyId": "11",  // 买方币种id
            "sellerCurrencyId": "7", // 卖方币种id
            "amountDecimal": 4,  // 数量精度
            "priceDecimal": 3,  //价格精度
            "minAmount": "0.0100000000", // 最小下单量
            "state": 1,  // 状态，-1:删除，0:停止交易，1:可用，2:暂停
            "openTime": 1557244800000,  // 开盘时间
            "defaultFee": "0.00100000",  // 默认费率
            "createUid": null, 
            "createTime": 0,
            "modifyUid": null,
            "modifyTime": 1561002404748,
            "combineMarketId": "",
            "isCombine": 0, 
            "isMining": 0  // 是否挖矿，0:否，1:是，
        },
        {
            "marketId": "290",
            "webId": "102",
            "serverId": "entrust_bw_23",
            "name": "ltc_usdt",
            "leverType": "1",
            "buyerCurrencyId": "11",
            "sellerCurrencyId": "21",
            "amountDecimal": 4,
            "priceDecimal": 2,
            "minAmount": "0.0010000000",
            "state": 1,
            "openTime": 1546358400000,
            "defaultFee": "0.00100000",
            "createUid": "wildwolf",
            "createTime": 1519439010079,
            "modifyUid": "wildwolf_002",
            "modifyTime": 1561002491508,
            "combineMarketId": "",
            "isCombine": 0,
            "isMining": 0
        },
//more market data here
    ],
    "resMsg": {
        "message": "success !",
        "method": null,
        "code": "1"
    }
}
```


### GET /exchange/config/controller/website/currencycontroller/getCurrencyList 获取币种列表


例：
```
https://www.bw.io/exchange/config/controller/website/currencycontroller/getCurrencyList
```

response 结构解析：

```
{
    "datas": [
        {
            "currencyId": "431",  // 币种id
            "name": "gxt",  //币种名称
            "alias": "gxt",  // 币种昵称
            "logo": "gxt.svg", // 币种logo
            "description": "gxt",  // 币种描述
            "descriptionEnglish": "gxt",  // 币种英文描述
            "defaultDecimal": 18,  // 币种小数位(精度)-优先级低于 market中的配置
            "createUid": null,
            "createTime": 1567995134910,  // 创建时间
            "modifyUid": null,
            "modifyTime": 0,
            "state": 1,  // 状态，默认值为1， -1:删除，0:禁用，1:启用，
            "mark": "gxt",  //币种符号
            "totalNumber": "0",  // 总量
            "publishNumber": "0",  // 已发行量
            "marketValue": "0",  // 总市值
            "isLegalCoin": 0,  // 是否为法币，0:否，1:是
            "needBlockUrl": 1,   // 是否
            "blockChainUrl": null,  // 区块查询地址
            "tradeSearchUrl": null,  //交易查询地址
            "tokenCoinsId": 0,   //如果大于0是另一种币的token，否则等于0
            "isMining": "0",  // 是否挖矿，0:否，1:是，
            "arithmetic": null,  //共识算法
            "founder": null,
            "teamAddress": null,
            "remark": null,   // 备注
            "tokenName": null,
            "isMemo": 0,
            "websiteCurrencyId": "7pp9pTt14G8",
            "drawFlag": 0,
            "rechargeFlag": 0,
            "drawFee": "1.00000000",
            "onceDrawLimit": 10000,
            "dailyDrawLimit": 10000,
            "timesFreetrial": "0",
            "hourFreetrial": "0",
            "dayFreetrial": "0",
            "minFee": "0",
            "inConfigTimes": 100,
            "outConfigTimes": 100,
            "minCash": "10000.00000000",
            "limitAmount": "0",
            "zbExist": false,
            "zone": 1
        },
// more currency data here
    ],
    "resMsg": {
        "message": "success !",
        "method": null,
        "code": "1"
    }
}
```


## 账户信息


### GET /exchange/user/controller/website/usercontroller/getuserinfo 获取市场列表


例：
```
https://www.bw.io/exchange/user/controller/website/usercontroller/getuserinfo
```


response 结构解析：

```
{
    "datas":{
        "kakaoPassword":null,  //kakao 密码(韩国)
        "bindKakao":"0",   //是否绑定kakao
        "userId":"7m5eLXXXXXC2q",  // userId
        "userType":1,  
        "userName":"",    // 用户名
        "loginName":"130***04",  // 登录名
        "nickName":"130***04",   // 昵称
        "photo":null,
        "countryCode":"+86",  //国家代码
        "mobile":"+86 130***04",  // 手机号
        "email":null,  // 邮箱
        "loginPwdLevel":2,  
        "safePwdLevel":"",
        "loginPwd":"1",
        "safePwd":null,
        "assistCoin":"btc",
        "isBusinesUser":0,
        "merchantName":"",
        "realAuth":"",
        "realName":"",
        "realAuthFailReason":"",
        "isBank":"",
        "realAuthType":"",
        "loginMobileAuth":0,
        "loginEmailAuth":0,
        "loginGoogleAuth":1,
        "mobileStatus":0,  // 审核状态，0:未审核，1:审核中
        "googleStatus":0,
        "mobileAuth":1,  
        "emailAuth":0,  //是否邮箱验证，0:否，1:是
        "googleAuth":1,  //是否谷歌验证，0:否，1:是
        "safePwdAuth":0,
        "isWechat":"",
        "isAlipay":"",
        "mobileAuthFailReason":"",
        "googleAuthFailReason":"",
        "recommendCode":"N2X1ZUxQXSEDMnE=",  // 推荐码
        "roleIds":null,
        "roleNames":null,
        "status":0,
        "loginAuth":3,
        "tradeAuth":1,
        "withdrawAuth":3,
        "externalUserId":null,
        "externalUidType":null,
        "recommendCount":null,  //推荐人数
        "registerTime":null,
        "verifyStatus":"0",
        "videoVerifyStatus":"0",
        "isTrue":false,
        "godLogin":null
    },
    "resMsg":{
        "message":"success !",
        "method":null,
        "code":"1"
    }
}
```



### GET /exchange/fund/controller/website/fundcontroller/findbypage 获取用户所有资金信息


例：
```
https://www.bw.io/exchange/fund/controller/website/fundcontroller/findbypage
```

请求参数:

|参数名称	|是否必须	|类型	|描述	|默认值	|取值范围|
|---------------|---------------|-------|-------|-------|-------|
| pageSize      |false          |int    |每页行数|||
| pageNum    |false          |int    | 页码 |||

response 结构解析：

```
{
    "datas":{
        "totalRow":6,
        "pageSize":99,
        "list":[
            {
                "depositAmount":"0",
                "amount":"0.000090000000000000",  // 当前币种可用数量
                "accountType":0,
                "depositAddress":"1Atxn1snU7kdPYUskdsTQ14tsZxNdLbwtq",
                "userId":"7m5eLPzwC2q",  // 用户id
                "currencyTypeId":2,  // 币种id
                "fundId":"F6527108784954171392",
                "freeze":"0.009900000000000000",  // 当前币种冻结数量
                "modifyTime":"2019-04-25 17:20:08.263325",
                "webId":"102",
                "createTime":"2019-04-25 17:20:02.647572",
                "withdrawalAmount":"0",
                "withdrawalQuota":"0"
            },
// more balance data here
        ],
        "pageNum":1
    },
    "resMsg":{
        "code":"1",
        "message":"success !"
    }
}
```


## 交易


### GET /exchange/entrust/controller/website/EntrustController/addEntrust 下单


例：
```
https://www.bw.io/exchange/entrust/controller/website/EntrustController/addEntrust
```

请求参数:

|参数名称	|是否必须	|类型	|描述	|默认值	|取值范围|
|---------------|---------------|-------|-------|-------|-------|
| amount      |true          |int    |下单数量|||
| type    |true          |int    | 页码 |||
| rangeType      |true          |int    |每页行数|||
| marketId    |true          |string    | 页码 |||
| price    |true          |int    | 页码 |||

> bw.com 的下单接口为异步下单接口，是否下单成功，请调用订单状态查询接口进行最终的确认；

response 结构解析：

```
{
    "datas":{
        "entrustId":"E6581105708337483776"   // 订单id
    },
    "resMsg":{
        "message":"success !",
        "method":null,
        "code":"1"
    }
}
```


### GET  /exchange/entrust/controller/website/EntrustController/cancelEntrust 撤单


例：
```
https://www.bw.io/exchange/entrust/controller/website/EntrustController/cancelEntrust
```

请求参数:

|参数名称	|是否必须	|类型	|描述	|默认值	|取值范围|
|---------------|---------------|-------|-------|-------|-------|
| entrustId      |true          |int    |订单id|||
| marketId    |true          |string    |市场id |||

> bw.com 的撤单接口为异步接口，是否撤单成功，请调用订单状态查询接口进行最终的确认；

response 结构解析：

```
{
    "datas":null,
    "resMsg":{
        "message":"success !",
        "method":null,
        "code":"1"
    }
}
```

### GET  /exchange/entrust/controller/website/EntrustController/getUserEntrustRecordFromCacheWithPage 按marketid 查询未成交订单


例：
```
https://www.bw.io/exchange/entrust/controller/website/EntrustController/getUserEntrustRecordFromCacheWithPage?marketId=318&pageIndex=1&pageSize=10
```

请求参数:

|参数名称	|是否必须	|类型	|描述	|默认值	|取值范围|
|---------------|---------------|-------|-------|-------|-------|
| marketId    |true          |string    |市场id |||
| pageSize      |true          |int    |每页条数|||
| pageIndex      |true          |int    |页码|||


response 结构解析：

```
{
    "datas":{
        "entrustList":[
            {
                "entrustId":"E6581108027628212224",  // 订单id
                "sequeueId":6581108027628212000,
                "webId":"102",
                "customerOrderId":null,
                "userId":"7m5eLPzwC2q",
                "price":"1450",   // 下单价格
                "rangeType":0,  // 区间类型，0:现价委托，1:区间委托
                "rangeHighPrice":null,
                "rangeLowPrice":null,
                "amount":"14.05",  // 下单数量
                "totalMoney":"20372.50",  // 总金额
                "completeAmount":"0",  // 已成交数量
                "completeTotalMoney":"0",  // 已成交金额
                "dealTimes":0,  // 交易处理次数
                "type":1,  // 订单类型，0:卖出，1:买入，-1:取消
                "entrustType":0,  // 委托类型，0:普通现价委托，1:杠杆委托
                "status":0,  // 订单状态，-2:资金冻结失败，下单失败，-1:资金不足，下单失败，0:挂单中，1:已取消， 2:已成交，3:部分成交  
                "freezeId":"Z6581108013560913920",
                "marketId":"318",  // 订单marketId
                "createTime":1569058424861,
                "originalWebId":"102",
                "originalMarketId":"318",   
                "hedgingId":null,
                "tempDealTimes":0,
                "availabelAmount":"14.05"  // 未成交数量
            }
        ],
        "totalRow":1, // 总行数
        "pageNum":1,  // 页码
        "pageSize":10,  // 每页条数
        "totalPage":1  // 总页数
    },
    "resMsg":{
        "message":"success !",
        "method":null,
        "code":"1"
    }
}
```




