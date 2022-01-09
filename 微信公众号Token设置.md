找到cloudfunctions\getAccessToken\index.js文件。  
然后将  
```
let appid = '微信公众号开发者id'; //微信公众号开发者id
let secret = '微信公众号开发者secret_key'; //微信公众号开发者secret_key
```
替换成自己微信公众号的appid和secret。  

参考https://developers.weixin.qq.com/community/develop/article/doc/0000a673f2ca3040d32971fbe51813  
将let token_url = 'token_url的地址';中的token_url设置成自己获取token的url。  

