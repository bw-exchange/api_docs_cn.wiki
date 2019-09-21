# API Reference

#### 签名规则，请详细看[签名规则说明文档]()

symbol 规则：
基础币种+计价币种。如BTC/USDT，symbol为btc_usdt；ETH/BTC， symbol为eth_btc。以此类推

接口列表

|接口数据类型	|请求方法	|类型|参数类型	|描述	|需要验签|
|---------------|---------------|----|---|--------|----------|
|市场行情|/api/data/v1/tickers|POST/GET|key=value|获取市场列表|N|
|市场行情|/exchange/config/controller/website/currencycontroller/getCurrencyList|POST||获取币种列表|N|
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