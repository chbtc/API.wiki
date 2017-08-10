### 获取ticker数据
```java
//# Request
{
	'event':'addChannel',
	'channel':'btc_cny_ticker',
}
//# Response
{
    "channel": "btc_cny_ticker",
    "date": "1472800466093",
    "no": 245539,
    "ticker": {
        "buy": "3826.94",
        "high": "3838.22",
        "last": "3826.94",
        "low": "3802.0",
        "sell": "3828.25",
        "vol": "90151.83"
    }
}
```
#### 请求参数
参数名称 | 类型 | 取值范围
---|---|---
event | String | 直接赋值addChannel
channel | String | btc_cny_ticker<br/>ltc_cny_ticker<br/>eth_cny_ticker<br/>etc_cny_ticker<br/>bts_cny_ticker<br/>eos_cny_ticker<br/>bcc_cny_ticker<br/>qtum_cny_ticker<br/>

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
date | long | 返回数据时服务器时间
high | float | 最高价
low | float | 最低价
buy | float | 买一价
sell | float | 卖一价
last | float | 最新成交价
vol | float | 成交量(最近的24小时)
channel | String |  当前请求的channel

### 获取市场深度
```java
//# Request
{
	'event':'addChannel',
	'channel':'btc_cny_depth',
}
//# Response
{
    "asks": [
        [
            3846.94,
            0.659
        ]...
    ],
    "bids": [
        [
            3826.94,
            4.843
        ]...
    ],
    "channel": "btc_cny_depth",
    "no": 245539
}
```
#### 请求参数
参数名称 | 类型 | 取值范围
---|---|---
event | String | 直接赋值addChannel
channel | String | btc_cny_depth<br/>ltc_cny_depth<br/>eth_cny_depth<br/>etc_cny_depth<br/>bts_cny_depth<br/>eos_cny_depth<br/>bcc_cny_depth<br/>qtum_cny_depth<br/>

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
asks | float | 卖方深度
bids | float | 买方深度
channel | String | 当前请求的channel

### 获取历史成交
```java
//# Request
{
	'event':'addChannel',
	'channel':'btc_cny_trades',
}
//# Response
{
	"data": [
		{
			"date":"1443428902",
			"price":"1565.91",
			"amount":"0.553",
			"tid":"37594617",
			"type":"sell",
			"trade_type":"ask"
		}...
	],
	"no": 1031995,
	"channel": "btc_cny_trades"
}
	
```
#### 请求参数
参数名称 | 类型 | 取值范围
---|---|---
event | String | 直接赋值addChannel
channel | String | btc_cny_trades<br/>ltc_cny_trades<br/>eth_cny_trades<br/>etc_cny_trades<br/>bts_cny_trades<br/>eos_cny_trades<br/>bcc_cny_trades<br/>qtum_cny_trades<br/>

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
date | long | 交易时间 
price | float | 交易价格 
amount | float | 交易数量 
tid | long | 交易生成ID 
type | String | buy/sell
trade_type | String | 委托类型，ask(卖)/bid(买)
channel | String | 当前请求的channel 