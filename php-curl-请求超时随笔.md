### 问题产生
线上发现curl 请求，接口返回http_code=0,查看了网上的资料,http_code 的大多是冲100 开始，比如：https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Status 对于0只有一句话：unable to access https://www.cnblogs.com/doseoer/p/5623285.html 并没有明确的解释。
### 解决问题
1.源码安装php<br>
2.因为curl是php的一个扩展，所以还需要安装扩展 <br>
3.查找源码位置<br>
```
PHP_FUNCTION(curl_getinfo)
{
	zval		*zid;
	php_curl	*ch;
	zend_long	option = 0;

	if (zend_parse_parameters(ZEND_NUM_ARGS(), "r|l", &zid, &option) == FAILURE) {
		return;
	}

	if ((ch = (php_curl*)zend_fetch_resource(Z_RES_P(zid), le_curl_name, le_curl)) == NULL) {
		RETURN_FALSE;
	}

	if (ZEND_NUM_ARGS() < 2) {
		char *s_code;
		/* libcurl expects long datatype. So far no cases are known where
		   it would be an issue. Using zend_long would truncate a 64-bit
		   var on Win64, so the exact long datatype fits everywhere, as
		   long as there's no 32-bit int overflow. */
		long l_code;
		double d_code;
```
源码中显示，http_code 初始化为0，当有值返回时，更新。<br>
4.进行验证 <br>

```
<?php
//phpinfo();
//exit;
// 创建一个cURL句柄
$ch = curl_init('http://www.baidu.com/');
curl_setopt($ch, CURLOPT_TIMEOUT_MS,1000);
// 执行
curl_exec($ch);

// 检查是否有错误发生
if(!curl_errno($ch))
{
    $info = curl_getinfo($ch);

    echo 'Took '  . ' seconds to send a request to ';
}else {
    $info = curl_getinfo($ch);
}
var_dump(curl_errno($ch),$info);
// Close handle
curl_close($ch);
```
当curl_errno返回28(即超时)时，http_code 初始化值 <br>
curl_errno的意思：https://www.php.net/manual/en/function.curl-errno.php 



