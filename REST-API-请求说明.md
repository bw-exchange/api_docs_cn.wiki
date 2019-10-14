## REST API 请求说明

BW为用户提供了一套完备的API，可以帮用户快速接入BW交易系统，实现程序化交易。

#### 1.访问地址
* 中国大陆用户:https://www.bw.io/
* 非中国大陆用户请使用:https://www.bw.com/

#### 2.REST API 提供的功能
* [市场行情](https://github.com/bw-exchange/api_docs_cn/wiki/REST-API-Reference#%E5%B8%82%E5%9C%BA%E8%A1%8C%E6%83%85)
* [交易品种信息](https://github.com/bw-exchange/api_docs_cn/wiki/REST-API-Reference#%E4%BA%A4%E6%98%93%E5%93%81%E7%A7%8D%E4%BF%A1%E6%81%AF)
* [账户信息](https://github.com/bw-exchange/api_docs_cn/wiki/REST-API-Reference#%E8%B4%A6%E6%88%B7%E4%BF%A1%E6%81%AF)
* [交易](https://github.com/bw-exchange/api_docs_cn/wiki/REST-API-Reference#%E4%BA%A4%E6%98%93)
* [充提币](https://github.com/bw-exchange/api_docs_cn/wiki/REST-API-Reference#%E5%85%85%E6%8F%90%E5%B8%81)

#### 3.注意事项:

* 限频规则
   * 公共接口，如市场行情接口，会根据请求IP来限制
   * 私有接口，如交易接口，会根据用户ID来限制
   * 具体接口的限频规则，参考接口描述
* 所有请求参数请按照 API 说明进行参数封装。
* 将封装好参数的 API 请求通过 POST 或 GET 的方式提交到服务器。
* Bw.com处理请求，并返回相应的 JSON 格式结果。
* 请使用 https 请求。
* 支持所有BW网站上交易中的交易对，上新币保持与网站同步。

#### 4.技术支持:
* 技术讨论群: [telegram](https://t.me/api_bw_com)（加群时请注明uid和编程语言），我们将尽力帮您答疑解惑。
