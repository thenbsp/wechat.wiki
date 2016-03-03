### 微信服务器 IP 列表

如果公众号基于安全等考虑，需要获知微信服务器的IP地址列表，以便进行相关限制，可以通过该接口获得微信服务器IP地址列表。

```php
use Thenbsp\Wechat\Wechat\ServerIp;

$serverIp = new ServerIp($accessToken);

var_dump($serverIp->getIps());
```

因为微信服务器 IP 大多数情况下不会发生改变，因此建议使用缓存来避免每次都请求接口从而提升性能。

```php
use Thenbsp\Wechat\Wechat\ServerIp;

$serverIp = new ServerIp($accessToken);
$serverIp->setCache($cacheDriver);

var_dump($serverIp->getIps());
```