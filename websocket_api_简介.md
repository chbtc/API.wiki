## WebSocket API
CHBTC为用户提供了一个简单的而又强大的API，旨在帮助用户快速高效的将CHBTC交易功能整合到自己应用当中。

## WebSocket服务地址
CHBTC WebSocket服务连接地址：wss://api.chbtc.com:9999/websocket

## 示例代码
目前支持C#、C++、HTML、JAVA、Python、VB 版本。其他语言版本会相继支持。如果在使用过程中有任何问题请联系我们API技术QQ群： 247789217，我们将在第一时间帮您解决技术问题。

签名方式： 先用sha加密secretkey，然后根据加密过的secretkey把请求的参数签名，请求参数按照ascii值排序加密，通过md5填充16位加密


```java
//......
/**
 * 获取用户资金信息
 * @param accessKey
 * @param secretKey
 */
public void getAccountInfo(){
	JSONObject data = new JSONObject(3,true);//3个参数的有序排列
	data.put("event", "addChannel");
	data.put("channel","getaccountinfo");
	data.put("accesskey", accessKey);
	
	String secret = EncryDigestUtil.digest(secretKey);//1.先用sha加密
	String sign = EncryDigestUtil.hmacSign(data.toString(), secret);//2.通过md5填充16位加密
	
	data.put("sign", sign);
    this.channel.writeAndFlush(new TextWebSocketFrame(data.toString()));
}
//......
```

## 访问限制
 - 单个用户限制每秒钟10次访问，一秒钟内10次以上的请求，将会视作无效。