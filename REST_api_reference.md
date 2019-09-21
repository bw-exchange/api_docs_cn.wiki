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
            "K",//dataType
            "318",//marketId
            "eth_qc",//symbol
            "1569048600",//timestamp
            "1533.34",//open
            "1533.34",//high
            "1533.34",//low
            "1533.34",//close
            "0.016",//volume
            "0",//change
            "1",//美元汇率
            "1M",Kline type
            "false",// is transfered
            "24.53"//成交额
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
        "318",//marketId
        "1536.26",//last price
        "1559.18",//high
        "1503.49",//low
        "13189.778",//24h volume
        "-0.02",// 24h changes
        "[[1, 1539.86], [2, 1537.77], [3, 1532.82], [4, 1541.81], [5, 1533.95], [6, 1536.26]]",//6小时收盘价列表
        "1532.3",//buy1
        "1539.9",//sell1
        "20182438.2354"// 24h 成交额, 即 sum(每一笔成交价 * 该笔的成交量)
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
            "T",// dataType
            "318",//marketId
            "1569049934",//timestamp
            "ETH_QC",//symbol
            "ask",//type,ask:sell,bid:buy
            "1535.77",//price
            "0.024"//amount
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
        "asks": [//type,asks:sell,bids:buy
            [
                "1538.38",//price
                "0.217"//amout
            ],
            [
                "1538.06",
                "0.239"
            ]
        ],
        "bids": [//type,asks:sell,bids:buy
            [
                "1528.81",//price
                "0.255"//amount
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


