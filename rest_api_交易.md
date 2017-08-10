### 委托下单
```java
//# Request
GET https://trade.chbtc.com/api/order?method=order
	&accesskey=accesskey&price=1024&amount=1.5&tradeType=1&currency=btc_cny
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "code": "1000",
    "message": "操作成功。",
    "id": "20131228361867"
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值order
accesskey | String | accesskey
price | float | 单价(btc_cny/ltc_cny/eth_cny/etc_cny/eos_cny保留小数后2位,bts_cny保留小数后4位)
amount | float |交易数量(btc,ltc,eth,etc,eos保留小数后3位,bts保留小数后1位)
tradeType | int | 交易类型1/0[buy/sell]
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
code | long | 返回代码
message | String | 提示信息
id | long | 委托挂单号

### 取消委托
```java
//# Request
GET https://trade.chbtc.com/api/cancelOrder?method=cancelOrder
	&accesskey=your_access_key&id=123456789&currency=btc_cny
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "code": "1000",
    "message": "操作成功。"
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值cancelOrder
accesskey | String | accesskey
id | long | 委托挂单号
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
code | long | 返回代码
message | String | 提示信息


### 获取委托买单或卖单
```java
//# Request
GET https://trade.chbtc.com/api/getOrder?method=getOrder
	&accesskey=your_access_key&id=123456789&currency=btc_cny
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "currency": "btc",
    "id": "20150928158614292",
    "price": 1560,
    "status": 3,
    "total_amount": 0.1,
    "trade_amount": 0,
    "trade_price" : 6000,
    "trade_date": 1443410396717,
    "trade_money": 0,
    "type": 0,
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值getOrder
accesskey | String | accesskey
id | long | 委托挂单号
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数


#### 响应数据
参数名称 | 类型 | 描述
---|---|---
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
id | long | 委托挂单号
price | float | 单价
status | int | 挂单状态(0：待成交,1：取消,2：交易完成,3：待成交未交易部份)
total_amount | float|  挂单总数量
trade_amount | float | 已成交数量
trade_date | long | 委托时间
trade_money | float | 已成交总金额
trade_price | float | 成交均价
type | int | 挂单类型 1/0[buy/sell]

### 获取多个委托买单或卖单，每次请求返回10条记录
```java
//# Request
GET https://trade.chbtc.com/api/getOrders?method=getOrders
	&accesskey=your_access_key&tradeType=1&currency=btc_cny&pageIndex=1
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
[
    {
        "currency": "btc",
        "id": "20150928158614292",
        "price": 1560,
        "status": 3,
        "total_amount": 0.1,
        "trade_amount": 0,
    	"trade_price" : 6000,
        "trade_date": 1443410396717,
        "trade_money": 0,
        "type": 0
    }...
]
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String |直接赋值getOrders
accesskey | String | accesskey
tradeType | int | 交易类型1/0[buy/sell]
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
pageIndex | int | 当前页数
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
currency | String | btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
id | long | 委托挂单号
price | float | 单价
status | int | 挂单状态(0：待成交,1：取消,2：交易完成,3：待成交未交易部份)
total_amount | float | 挂单总数量
trade_amount | float | 已成交数量
trade_date | long | 委托时间
trade_money | float | 已成交总金额
trade_price | float | 成交均价
type | int | 挂单类型 1/0[buy/sell]

### (新)获取多个委托买单或卖单，每次请求返回pageSize<100条记录
```java
//# Request
GET https://trade.chbtc.com/api/getOrdersNew?method=getOrdersNew
	&accesskey=your_access_key&tradeType=1&currency=btc_cny&pageIndex=1
	&pageSize=20&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
[
    {
        "currency": "btc",
        "id": "20150928158614292",
        "price": 1560,
        "status": 3,
        "total_amount": 0.1,
        "trade_amount": 0,
    	"trade_price" : 6000,
        "trade_date": 1443410396717,
        "trade_money": 0,
        "type": 0
    }...
]
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值getOrdersNew
accesskey | String | accesskey
tradeType | int | 交易类型1/0[buy/sell]
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
pageIndex | int | 当前页数
pageSize | int | 每页数量
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
currency | String | btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
id | long | 委托挂单号
price | float | 单价
status | int | 挂单状态(0：待成交,1：取消,2：交易完成,3：待成交未交易部份)
total_amount | float | 挂单总数量
trade_amount | float | 已成交数量
trade_date | long | 委托时间
trade_money | float | 已成交总金额
trade_price | float | 成交均价
type | int | 挂单类型 1/0[buy/sell]

### 与getOrdersNew的区别是取消tradeType字段过滤，可同时获取买单和卖单，每次请求返回pageSize<100条记录
```java
//# Request
GET https://trade.chbtc.com/api/getOrdersIgnoreTradeType?method=getOrdersIgnoreTradeType
	&accesskey=your_access_key&currency=btc_cny&pageIndex=1
	&pageSize=20&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
[
    {
        "currency": "btc",
        "id": "20150928158614292",
        "price": 1560,
        "status": 3,
        "total_amount": 0.1,
        "trade_amount": 0,
    	"trade_price" : 6000,
        "trade_date": 1443410396717,
        "trade_money": 0,
        "type": 0
    }...
]
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String |直接赋值getOrdersIgnoreTradeType
accesskey | String | accesskey
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
pageIndex | int | 当前页数
pageSize | int | 每页数量
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
currency | String | btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
id | long | 委托挂单号
price | float | 单价
status | int | 挂单状态(0：待成交,1：取消,2：交易完成,3：待成交未交易部份)
total_amount | float | 挂单总数量
trade_amount | float | 已成交数量
trade_date | long | 委托时间
trade_money | float | 已成交总金额
trade_price | float | 成交均价
type | int | 挂单类型 1/0[buy/sell]

### 获取未成交或部份成交的买单和卖单，每次请求返回pageSize<=100条记录
```java
//# Request
GET https://trade.chbtc.com/api/getUnfinishedOrdersIgnoreTradeType?method=getUnfinishedOrdersIgnoreTradeType
	&accesskey=your_access_key&currency=btc_cny&pageIndex=1&pageSize=20
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
[
    {
        "currency": "btc",
        "id": "20150928158614292",
        "price": 1560,
        "status": 3,
        "total_amount": 0.1,
        "trade_amount": 0,
    	"trade_price" : 6000,
        "trade_date": 1443410396717,
        "trade_money": 0,
        "type": 0
    }...
]
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值order
accesskey | String | accesskey
currency | String | 	btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
pageIndex | int | 当前页数
pageSize | int | 每页数量
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
currency | String | btc_cny/ltc_cny/eth_cny/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_cny
id | long | 委托挂单号
price | float | 单价
status | int | 挂单状态(0：待成交,1：取消,2：交易完成,3：待成交未交易部份)
total_amount | float | 挂单总数量
trade_amount | float | 已成交数量
trade_date | long | 委托时间
trade_money | float | 已成交总金额
trade_price | float | 成交均价
type | int |  挂单类型 1/0[buy/sell]

### 获取用户信息
```java
//# Request
GET https://trade.chbtc.com/api/getAccountInfo?method=getAccountInfo
	&accesskey=your_access_key&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "result": {
        "base": {
            "auth_google_enabled": true,
            "auth_mobile_enabled": true,
            "trade_password_enabled": true,
            "username": "xxxxxx"
        },
        "totalAssets" : "123.551",
        "netAssets" : "332.31",
        "balance": {
            "CNY": {
                "amount": "471.88165",
                "currency": "CNY",
                "symbol": "%EF%BF%A5"
            },
            "BTC": {
                "amount": "0.00015285",
                "currency": "BTC",
                "symbol": "%E0%B8%BF"
            },
            "LTC": {
                "amount": "0.98076355",
                "currency": "LTC",
                "symbol": "%C5%81"
            },
            "ETH": {
                "amount": "0",
                "currency": "ETH",
                "symbol": "E"
            },
            "ETC": {
                "amount": "0.0965",
                "currency": "ETC",
                "symbol": "e"
            },
            "BTS": {
                "amount": "0.09",
                "currency": "BTS",
                "symbol": "BTS"
            },
            "EOS": {
                "amount": "0.09",
                "currency": "EOS",
                "symbol": "EOS"
            },
            "BCC": {
                "amount": "0.09",
                "currency": "BCC",
                "symbol": "BCC"
            },
            "QTUM": {
                "amount": "0.09",
                "currency": "QTUM",
                "symbol": "QTUM"
            }
        },
        "frozen": {
            "CNY": {
                "amount": "0",
                "currency": "CNY",
                "symbol": "%EF%BF%A5"
            },
            "BTC": {
                "amount": "0.00012731",
                "currency": "BTC",
                "symbol": "%E0%B8%BF"
            },
            "LTC": {
                "amount": "0",
                "currency": "LTC",
                "symbol": "%C5%81"
            },
            "ETH": {
                "amount": "0",
                "currency": "ETH",
                "symbol": "E"
            },
            "ETC": {
                "amount": "0",
                "currency": "ETC",
                "symbol": "e"
            },
            "BTS": {
                "amount": "0.09",
                "currency": "BTS",
                "symbol": "BTS"
            },
            "EOS": {
                "amount": "0.09",
                "currency": "EOS",
                "symbol": "EOS"
            },
            "BCC": {
                "amount": "0.09",
                "currency": "BCC",
                "symbol": "BCC"
            },
            "QTUM": {
                "amount": "0.09",
                "currency": "QTUM",
                "symbol": "QTUM"
            }
        },
        "p2p": {
            "inCNY": 0,
            "inBTC": 0,
            "inLTC": 0,
            "inETH": 0,
            "inETC": 0,
            "inBTS": 0,
            "inEOS": 0,
            "inBCC": 0,
            "inQTUM": 0,
            "outCNY": 0,
            "outBTC": 0,
            "outLTC": 0,
            "outETH": 0,
            "outETC": 0,
            "outBTS": 0,
            "outEOS": 0,
            "outBCC": 0,
            "outQTUM": 0
        }
    },
    "limit": 20
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值getAccountInfo
accesskey | String | accesskey
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
auth_google_enabled | boolean | 是否开通谷歌验证
auth_mobile_enabled | boolean | 是否开通手机验证
trade_password_enabled | boolean | 是否开通交易密码
username | String | 用户名
totalAssets | float | 折合总资产(RMB)
netAssets | float | 净资产(RMB)
balance | float | 余额
frozen | float | 冻结
p2p | float | 融资融币

### 获取用户充值地址
```java
//# Request
GET https://trade.chbtc.com/api/getUserAddress?method=getUserAddress
	&accesskey=your_access_key&currency=btc
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "code": 1000,
    "message": {
        "des": "success",
        "isSuc": true,
        "datas": {
            "key": "0x0af7f36b8f09410f3df62c81e5846da673d4d9a9"
        }
    }
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值getUserAddress
accesskey | String | accesskey
currency | String | btc/ltc/eth/etc/bts/eos/qtum
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
key | String | 地址

### 获取用户认证的提现地址
```java
//# Request
GET https://trade.chbtc.com/api/getWithdrawAddress?method=getWithdrawAddress
	&accesskey=your_access_key&currency=btc
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "code": 1000,
    "message": {
        "des": "success",
        "isSuc": true,
        "datas": {
            "key": "0x0af7f36b8f09410f3df62c81e5846da673d4d9a9"
        }
    }
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值getWithdrawAddress
accesskey | String | accesskey
currency | String | btc/ltc/eth/etc/bts/eos/qtum
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

### 响应数据
参数名称 | 类型 | 描述
---|---|---
key | String | 地址

### 获取数字资产提现记录
```java
//# Request
GET https://trade.chbtc.com/api/getWithdrawRecord?method=getWithdrawRecord
	&accesskey=your_access_key&currency=btc&pageIndex=1&pageSize=10
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "code": 1000,
    "message": {
        "des": "success",
        "isSuc": true,
        "datas": {
            "list": [
                {
                    "amount": 0.01,
                    "fees": 0.001,
                    "id": 2016042556231,
                    "manageTime": 1461579340000,
                    "status": 3,
                    "submitTime": 1461579288000,
                    "toAddress": "14fxEPirL9fyfw1i9EF439Pq6gQ5xijUmp"
                }...
            ],
            "pageIndex": 1,
            "pageSize": 10,
            "totalCount": 4,
            "totalPage": 1
        }
    }
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值getWithdrawRecord
accesskey | String | accesskey
currency | String | 	btc/ltc/eth/etc/bts/eos/qtum
pageIndex | int | 当前页数
pageSize | int | 每页数量
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
code | long | 返回代码
message | String | 提示信息
amount | float | 提现金额
fees | float | 提现手续费
id | long | 提现记录id
manageTime | long | 提现处理的时间的时间戳
submitTime | long | 提现发起的时间的时间戳
toAddress | String | 提现的接收地址

### 获取数字资产充值记录
```java
//# Request
GET https://trade.chbtc.com/api/getChargeRecord?method=getChargeRecord
	&accesskey=your_access_key&currency=btc&pageIndex=1&pageSize=10
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "code": 1000,
    "message": {
        "des": "success",
        "isSuc": true,
        "datas": {
            "list": [
                {
                    "address": "1FKN1DZqCm8HaTujDioRL2Aezdh7Qj7xxx",
                    "amount": "1.00000000",
                    "confirmTimes": 1,
                    "currency": "BTC",
                    "description": "确认成功",
                    "hash": "7ce842de187c379abafadd64a5fe66c5c61c8a21fb04edff9532234a1dae6xxx",
                    "id": 558,
                    "itransfer": 1,
                    "status": 2,
                    "submit_time": "2016-12-07 18:51:57"
                }...
            ],
            "pageIndex": 1,
            "pageSize": 10,
            "total": 8
        }
    }
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值getChargeRecord
accesskey | String | accesskey
currency | String | btc/ltc/eth/etc/bts/eos/qtum
pageIndex | int | 当前页数
pageSize | int | 每页数量
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
code | long | 返回代码
message | String | 提示信息
amount | float | 充值金额
confirmTimes | int | 充值确认次数
currency | String | 充值货币类型(大写)
description | String | 充值记录状态描述
hash | String | 充值交易号
id | long |  充值记录id
itransfer | int | 是否内部转账，1是0否
status | int | 状态(0等待确认，1充值失败，2充值成功)
submit_time | String | 充值时间
address | String | 充值地址


### 获取人民币提现记录
```java
//# Request
GET https://trade.chbtc.com/api/getCnyWithdrawRecord?method=getCnyWithdrawRecord
	&accesskey=your_access_key&pageIndex=1&pageSize=10
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "code": 1000,
    "message": {
        "des": "success",
        "isSuc": true,
        "datas": {
            "list": [
                {
                    "account": "****4523",
                    "amount": 1000,
                    "bank": "中国邮政银行",
                    "date": 1473155402000,
                    "description": "预计09月07日24点前到账<p class=\"auditico2\"></p>",
                    "fee": 5,
                    "serial_number": 2016090686300,
                    "status": 3,
                    "type": "易宝支付"
                }...
            ],
            "pageIndex": 1,
            "pageSize": 10,
            "total": 20
        }
    }
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值getCnyWithdrawRecord
accesskey | String | accesskey
pageIndex | int | 当前页数
pageSize | int | 每页数量
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
code | long | 返回代码
message | String | 提示信息
account | long | 收款账号(只显示后4位)
amount | float | 提现金额
date | long | 提现时间，格式为时间戳
description | String | 提现记录状态描述
fees | float | 提现手续费
serial_number | long | 提现记录id
status | int | 提现记录状态(10等待实名认证，6等待确认，4提现成功，14提现中，3提现中，5提现失败)
type | String | 提现类型

### 获取人民币充值记录
```java
//# Request
GET https://trade.chbtc.com/api/getCnyChargeRecord?method=getCnyChargeRecord
	&accesskey=your_access_key&pageIndex=1&pageSize=10
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "code": 1000,
    "message": {
        "des": "success",
        "isSuc": true,
        "datas": {
            "list": [
                {
                    "account": "6212867603158157",
                    "amount": 1234,
                    "date": 1460102487000,
                    "description": "成功<p class=\"auditico3\"></p>",
                    "serial_number": 20160408241,
                    "status": 0,
                    "type": "线下银行汇款"
                }...
            ],
            "pageIndex": 1,
            "pageSize": 10,
            "total": 32
        }
    }
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
method | String | 直接赋值getChargeRecord
accesskey | String | accesskey
pageIndex | int | 当前页数
pageSize | int | 每页数量
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
code | long |  返回代码
message | String | 提示信息
account | long | 充值账号
amount | float | 充值金额
date | long | 充值时间
description | String | 充值状态描述
serial_number | long | 充值记录id
status | int | 充值状态(9等待处理，1充值失败，0充值成功，13充值已过期，8已取消，2处理中，10等待实名认证)
type | String | 充值类型

### 提现
```java
//# Request
GET https://trade.chbtc.com/api/withdraw?accesskey=your_access_key
	&amount=0.01&currency=btc&fees=0.001&itransfer=0&method=withdraw
	&receiveAddr=14fxEPirL9fyfw1i9EF439Pq6gQ5xijUmp&safePwd=资金安全密码
	&sign=请求加密签名串&reqTime=当前时间毫秒数
//# Response
{
    "code": 1000,
    "message": "success",
    "id": "提现记录id"
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
accesskey | String | accesskey
amount | float | 提现金额
currency | String | btc/ltc/eth/etc/bts/eos/qtum
fees | float | 提现矿工费<br/>比特币最低是0.0003<br/>莱特币最低是0.001<br/>以太币最低是0.01<br/>ETC最低是0.01<br/>BTS最低是3<br/>EOS最低是1<br/>QTUM最低是0.1
itransfer | int | 是否同意bitbank系内部转账(0不同意，1同意，默认不同意)
method | String | 直接赋值withdraw
receiveAddr | String | 接收地址（必须是认证了的地址，bts的话，以"账户_备注"这样的格式）
safePwd | String | 资金安全密码
sign | String | 请求加密签名串
reqTime | long | 当前时间毫秒数

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
code | long | 返回代码
message | String | 提示信息
id | long | 提现记录id