# API Reference
请务必设置user agent为 'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36'

## Rest API
CHBTC为用户提供了一个简单的而又强大的API，旨在帮助用户快速高效的将CHBTC交易功能整合到自己应用当中。如果在使用过程中有任何问题，请联系我们技术讨论QQ群：247789217 ，我们将为您做出最权威的解答。

### 访问限制
 - 单个IP限制每分钟1000次访问，超过1000次将被锁定1小时，一小时后自动解锁。
 - 单个用户限制每秒钟10次访问，一秒钟内10次以上的请求，将会视作无效。
 - K线接口每秒只能请求一次数据。