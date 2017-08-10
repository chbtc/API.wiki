## Rest API
请务必设置user agent为 'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36'

CHBTC为用户提供了一个简单的而又强大的API，旨在帮助用户快速高效的将CHBTC交易功能整合到自己应用当中。
目前支持C#、C++、HTML、JAVA、Python、VB 版本。其他语言版本会相继支持。如果在使用过程中有任何问题请联系我们API技术QQ群： 247789217，我们将在第一时间帮您解决技术问题。

## 示例代码
签名方式： 先用sha加密secretkey，然后根据加密过的secretkey把请求的参数签名，请求参数按照ascii值排序加密，通过md5填充16位加密

```java
//......
try{
	//......
	String accesskey = "your_access_key";
	String secretkey = "your_secret_key";
	String baseURL = "https://trade.chbtc.com/api/order";
	String params = "method=order&accesskey="+accesskey+"&price=4024.52&amount=1.52&tradeType=1&currency=btc";
	String secret = EncryDigestUtil.digest(secretkey);
	String sign = EncryDigestUtil.hmacSign(params, secret);
	String url = baseURL + "?" + params + "&sign=" + sign + "&reqTime=" + System. currentTimeMillis();
	String result = doRequest(url);
	//......
}catch(Exception ex){
	ex.printStackTrace();
}
//......
```

### 访问限制
 - 单个IP限制每分钟1000次访问，超过1000次将被锁定1小时，一小时后自动解锁。
 - 单个用户限制每秒钟10次访问，一秒钟内10次以上的请求，将会视作无效。
 - K线接口每秒只能请求一次数据。