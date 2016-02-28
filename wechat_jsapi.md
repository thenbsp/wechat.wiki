## 生成 Jsapi 配置文件

生成 ``Jsapi`` 配置文件需要 ``Jsapi Ticket``，而获取 ``Jsapi Ticket`` 需要全局 ``AccessToken``，因此需要注入全局 ``AccessToken``，``Jsapi Ticket`` 目前有效期为 ``7200`` 秒，我们需要注入缓存将它缓存到本地：

```php
use Thenbsp\Wechat\Wechat\Jsapi;

$jsapi = new Jsapi($accessToken);
$jsapi->setCache($cache);
```