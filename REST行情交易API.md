# API Reference
请务必设置user agent为 'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36'
## 行情API
获取CHBTC最新市场行情数据
### 获取ticker数据
```java
//# Request
GET http://api.chbtc.com/data/v1/ticker?currency=eth_cny
//# Response
{
    "ticker": {
        "high": "0.033153",
        "low": "0.030352",
        "buy": "0.030728",
        "sell": "0.030751",
        "last": "0.030729",
        "vol": "838.98"
    }
}
```
### 请求参数
参数名称 | 类型 | 取值范围
---|---|---
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny

### 响应数据
参数名称 | 类型 | 描述
---|---|---
high | float | 最高价
low | float | 最低价
buy | float | 买一价
sell | float | 卖一价
last | float | 最新成交价
vol | float | 成交量(最近的24小时)

### 获取市场深度
```java
//# Request
GET http://api.chbtc.com/data/v1/depth?currency=eth_cny&size=3&merge=0.1
//# Response
{
    "asks": [
        [
            83.28,
            11.8
        ]...
    ],
    "bids": [
        [
            81.91,
            3.65
        ]...
    ],
    "timestamp" : 时间戳
}
```
### 请求参数
参数名称 | 类型 | 取值范围
---|---|---
currency | String | btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny
size | int | 档位1-50，如果有合并深度，只能返回5档深度
merge | float | btc_cny : 可选1,0.1 <br/> ltc_cny : 可选0.5,0.3,0.1 <br/> eth_cny : 可选0.5,0.3,0.1 <br/> etc_cny : 可选0.3,0.1 <br/> bts_cny : 可选1,0.1,0.01 <br/> eos_cny : 可选1,0.1,0.01 <br/> bcc_cny : 可选1,0.1


### 响应数据
参数名称 | 类型 | 描述
---|---|---
asks | float | 卖方深度
bids | float | 买方深度
timestamp | long | 此次深度的产生时间戳

### 获取历史成交
```java
//# Request
GET http://api.chbtc.com/data/v1/trades?currency=eth_cny
//# Response
[
    {
        "amount": 0.541,
        "date": 1472711925,
        "price": 81.87,
        "tid": 16497097,
        "trade_type": "ask",
        "type": "sell"
    }...
]
```
### 请求参数
参数名称 | 类型 | 取值范围
---|---|---
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny
since | long |从指定交易ID后50条数据

### 响应数据
参数名称 | 类型 | 描述
---|---|---
date | long | 交易时间(时间戳)
price | float | 交易价格
amount | float | 交易数量
tid | long | 交易生成ID
type | String | 交易类型，buy(买)/sell(卖)
trade_type | String | 委托类型，ask(卖)/bid(买)

### 获取K线
```java
//# Request
GET http://api.chbtc.com/data/v1/kline?currency=btc_cny
//# Response
{
    "data": [
        [
            1472107500000,
            3840.46,
            3843.56,
            3839.58,
            3843.3,
            492.456
        ]...
    ],
    "moneyType": "cny",
    "symbol": "btc"
}
```
### 请求参数
参数名称 | 类型 | 取值范围
---|---|---
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny

### 响应数据
参数名称 | 类型 | 描述
---|---|---
data | String | k线内容
moneyType | String | 买入货币
symbol | String | 卖出货币
data : 内容说明 |  | [1417536000000, 时间戳<br/>2370.16, 开<br/>2380, 高<br/>2352,低<br/>2367.37, 收<br/>17259.83 交易量] 