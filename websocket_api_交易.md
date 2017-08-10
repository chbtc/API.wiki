### 委托下单
```java
//# Request
{
    "accesskey": your key,
    "amount": 0.01,
    "channel": "btc_cny_order",
    "event": "addChannel",
    "no": "14728151154382111746154",
    "price": 100,
    "sign": 签名,
    "tradeType": 1
}
//# Response
{
    "success": true,
    "code": 1000,
    "data": {
        "entrustId": 20160902387645980
    },
    "channel": "btc_cny_order",
    "message": "操作成功。",
    "no": "1472814915375-100415361"
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
event | String | 直接赋值addChannel
accesskey | String | accesskey
amount | float | 交易数量(btc,ltc,eth,etc,eos,qtum保留小数后3位,bts保留小数后1位)
channel | String | 交易币种_购买币种_order
event | String | 直接赋值addChannel
no | String | 请求的唯一标识，用于在返回内容时区分
price | float | 单价(cny保留小数后2位,btc保留小数后6位)
tradeType | int | 交易类型1/0[buy/sell]
sign | String | 请求加密签名串

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
code | long | 返回代码
message | String | 提示信息
entrustId | long | 委托挂单号
channel | String | 请求的频道
no | String | 请求的唯一标识，用于在返回内容时区分

### 取消委托
```java
//# Request
{
    "accesskey": your key,
    "channel": "btc_cny_cancelorder",
    "event": "addChannel",
    "id": 20160902387645980,
    "no": "1472814987517496849777",
    "sign": 签名,
}
//# Response
{
    "success": true,
    "code": 1000,
    "channel": "btc_cny_cancelorder",
    "message": "操作成功。",
    "no": "1472814987517496849777"
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
accesskey | String | accesskey
channel | String | 交易币种_购买币种_cancelorder
event | String | 直接赋值addChannel
id | long | 委托单id
no | String | 请求的唯一标识，用于在返回内容时区分
sign | String | 请求加密签名串


#### 响应数据
参数名称 | 类型 | 描述
---|---|---
code | long | 返回代码
message | String | 提示信息
channel | String | 请求的频道
no | String | 请求的唯一标识，用于在返回内容时区分

### 获取委托买单或卖单
```java
//# Request
{
    "accesskey": your key,
    "channel": "btc_cny_getorder",
    "event": "addChannel",
    "id": 20160902387645980,
    "no": "14728149875431230591268",
    "sign": 签名,
}
//# Response
{
    "success": true,
    "code": 1000,
    "data": {
        "currency": "btc_cny",
        "fees": 0,
        "id": "20160902387645980",
        "price": 100,
        "status": 0,
        "total_amount": 0.01,
        "trade_amount": 0,
    	"trade_price" : 6000,
        "trade_date": 1472814905567,
        "trade_money": 0,
        "type": 1
    },
    "channel": "btc_cny_getorder",
    "message": "操作成功。",
    "no": "14728149875431230591268"
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
accesskey | String | accesskey
channel | String | 交易币种_购买币种_getorder
event | String | 直接赋值addChannel
id | long | 委托挂单号
no | String | 请求的唯一标识，用于在返回内容时区分
sign | String | 请求加密签名串

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
id | long | 委托挂单号
type | int | 挂单类型 1/0[buy/sell]
currency | String | 交易类型（目前仅支持btc_cny/ltc_cny/eth_cny/eth_btc/etc_cny/bts_cny/eos_cny/bcc_cny/qtum_bcc）
trade_amount | float | 已成交数量
trade_money | float | 已成交总金额
trade_price | float | 成交均价
total_amount | float | 挂单总数量
trade_date | long | 委托时间
fees | float | 交易手续费,卖单的话,显示的是收入货币(如人民币);买单的话,显示的是买入货币(如etc)
status | int | 挂单状态(0：待成交,1：取消,2：交易完成,3：待成交未交易部份)
code | long | 返回代码
message | String | 提示信息
channel | String | 请求的频道
no | String | 请求的唯一标识，用于在返回内容时区分


### 获取多个委托买单或卖单，每次请求返回10条记录
```java
//# Request
{
    "accesskey": "your key",
    "channel": "btc_cny_getorders",
    "event": "addChannel",
    "no": "14728004752031866329548",
    "pageIndex": 1,
    "sign": 签名,
    "tradeType": 1
}
//# Response
{
    "success": true,
    "code": 1000,
    "data": [
        {
            "currency": "btc_cny",
            "fees": 0,
            "id": "20160901385862136",
            "price": 3700,
            "status": 0,
            "total_amount": 1.845,
            "trade_amount": 0,
    		"trade_price" : 6000,
            "trade_date": 1472706387742,
            "trade_money": 0,
            "type": 1
        }...
    ],
    "channel": "btc_cny_getorders",
    "message": "操作成功",
    "no": "14728004752031866329548"
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
accesskey | String | accesskey
channel | String | 交易币种_购买币种_getorders
event | String | 直接赋值addChannel
no | String | 请求的唯一标识，用于在返回内容时区分
pageIndex | int | 当前页数
tradeType | int |交易类型1/0[buy/sell]

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
currency | String | 交易类型（目前仅支持btc_cny/ltc_cny/eth_cny/eth_btc/etc_cny/bts_cny/eos_cny/qtum_cny）
id | long | 委托挂单号
price | float | 单价
status | int | 挂单状态(0：待成交,1：取消,2：交易完成,3：待成交未交易部份)
total_amount | float | 挂单总数量
trade_amount | float | 已成交数量
trade_date | long | 委托时间
trade_money | float | 已成交总金额
trade_price | float | 成交均价
type | int | 挂单类型 1/0[buy/sell]
fees | float | 交易手续费,卖单的话,显示的是收入货币(如人民币);买单的话,显示的是买入货币(如etc)
code | long | 返回代码
message | String | 提示信息
channel | String | 请求的频道
no | String |  请求的唯一标识，用于在返回内容时区分
						

### 与getOrdersNew的区别是取消tradeType字段过滤，可同时获取买单和卖单，每次请求返回pageSize<100条记录
```java
//# Request
{
    "accesskey": "your key",
    "channel": "btc_cny_getordersignoretradetype",
    "event": "addChannel",
    "no": "1472800475206-1927246702",
    "pageIndex": 1,
    "pageSize": 10,
    "sign": 签名,
    "tradeType": 1
}
//# Response
{
    "success": true,
    "code": 1000,
    "data": [
        {
            "currency": "btc_cny",
            "fees": 0,
            "id": "20160901385862136",
            "price": 3700,
            "status": 0,
            "total_amount": 1.845,
            "trade_amount": 0,
    		"trade_price" : 6000,
            "trade_date": 1472706387742,
            "trade_money": 0,
            "type": 1
        }...
    ],
    "channel": "btc_cny_getordersignoretradetype",
    "message": "操作成功",
    "no": "1472800475205-217627433"
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
accesskey | String | accesskey
channel | String | 交易币种_购买币种_getordersignoretradetype
event | String | 直接赋值addChannel
no | String | 请求的唯一标识，用于在返回内容时区分
pageIndex | int | 当前页数
pageSize | int |每页数量

#### 响应数据
参数名称 | 类型 | 描述
---|---|---
currency | String | 交易类型（目前仅支持btc_cny/ltc_cny/eth_cny/eth_btc/etc_cny/bts_cny/eos_cny/qtum_cny）
id | long | 委托挂单号
price | float | 单价
status | int | 挂单状态(0：待成交,1：取消,2：交易完成,3：待成交未交易部份)
total_amount | float | 挂单总数量
trade_amount | float | 已成交数量
trade_date | long | 委托时间
trade_money | float | 已成交总金额
trade_price | float | 成交均价
type | int |  挂单类型 1/0[buy/sell]
fees | float | 交易手续费,卖单的话,显示的是收入货币(如人民币);买单的话,显示的是买入货币(如etc)
code | long | 返回代码
message | String | 提示信息
channel | String | 请求的频道
no | String | 请求的唯一标识，用于在返回内容时区分


### 获取用户信息
```java
//# Request
//# Request
{
	'accesskey':'your key',
	'channel':'getaccountinfo',
	'event':'addChannel',
	'no' : 请求的唯一标识，用于在返回内容时区分,
	'sign':签名
}
//# Response
{
    "success": true,
    "code": 1000,
    "data": {
        "base": {
            "auth_google_enabled": true,
            "auth_mobile_enabled": true,
            "trade_password_enabled": true,
            "username": "xxxxxx"
        },
        "totalAssets" : 123.551,
        "netAssets" : 332.31,
        "balance": {
            "CNY": {
                "amount": 471.88165,
                "currency": "CNY",
                "symbol": "%EF%BF%A5"
            },
            "BTC": {
                "amount": 0.00015285,
                "currency": "BTC",
                "symbol": "%E0%B8%BF"
            },
            "LTC": {
                "amount": 0.98076355,
                "currency": "LTC",
                "symbol": "%C5%81"
            },
            "ETH": {
                "amount": 0,
                "currency": "ETH",
                "symbol": "E"
            },
            "ETC": {
                "amount": 0.0965,
                "currency": "ETC",
                "symbol": "e"
            },
            "BTS": {
                "amount": 0.09,
                "currency": "BTS",
                "symbol": "BTS"
            },
            "EOS": {
                "amount": 0.09,
                "currency": "EOS",
                "symbol": "EOS"
            },
            "BCC": {
                "amount": 0.09,
                "currency": "BCC",
                "symbol": "BCC"
            },
            "QTUM": {
                "amount": 0.09,
                "currency": "QTUM",
                "symbol": "QTUM"
            }
        },
        "frozen": {
            "CNY": {
                "amount": 0,
                "currency": "CNY",
                "symbol": "%EF%BF%A5"
            },
            "BTC": {
                "amount": 0.00012731,
                "currency": "BTC",
                "symbol": "%E0%B8%BF"
            },
            "LTC": {
                "amount": 0,
                "currency": "LTC",
                "symbol": "%C5%81"
            },
            "ETH": {
                "amount": 0,
                "currency": "ETH",
                "symbol": "E"
            },
            "ETC": {
                "amount": 0,
                "currency": "ETC",
                "symbol": "e"
            },
            "BTS": {
                "amount": 0.09,
                "currency": "BTS",
                "symbol": "BTS"
            },
            "EOS": {
                "amount": 0.09,
                "currency": "EOS",
                "symbol": "EOS"
            },
            "BCC": {
                "amount": 0.09,
                "currency": "BCC",
                "symbol": "BCC"
            },
            "QTUM": {
                "amount": 0.09,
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
    "channel": "getaccountinfo",
    "message": "操作成功",
    "no": "1472800475208417337308"
}
```
#### 请求参数
##### 请求参数说明(加密签名请根据这个顺序签名,Sign和ReqTime不用加入待签名字符串)
参数名称 | 类型 | 取值范围
---|---|---
accesskey | String | accesskey
channel | String | getaccountinfo
event | String | 直接赋值addChannel
no | String | 请求的唯一标识，用于在返回内容时区分
sign |String | 签名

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
amount | float | 余额
currency | String | 币种
symbol | String | 货币符号（encodeURI编码）
code | long | 返回代码
message | String | 提示信息
channel | String | 请求的频道
no | String | 请求的唯一标识，用于在返回内容时区分