### 获取 AccessToken

``AccessToken`` 是公众号的全局唯一接口调用凭据，通过公众号 ``appid`` 和 ``appsecret`` 获取，下面代码中，``AccessToken::getTokenString()`` 方法将返回 ``AccessToken`` 字符串。

```php
<?php

use Thenbsp\Wechat\Wechat\AccessToken;

$accessToken = new AccessToken('appid', 'appsecret');

var_dump($accessToken->getTokenString());

?>
```

### 缓存 AccessToken

``AccessToken`` 的有效期目前为 7200 秒，重复获取将导致上次获取的 ``AccessToken`` 失效，因此我们需要将它缓存到本地，在下面演示中，我们使用了 ``doctrine`` 的文件缓存：

```php
use Thenbsp\Wechat\Wechat\AccessToken;
use Doctrine\Common\Cache\FilesystemCache;

$cacheDriver = new FilesystemCache('./cacheDir');

$accessToken = new AccessToken('appid', 'appsecret');
$accessToken->setCache($cacheDriver);

var_dump($accessToken->getTokenString());
```

``doctrine`` 包含 ``文件缓存``、``APC 缓存``、``Memcache 缓存``，``Memcached 缓存``、``Xcache 缓存``，``Redis 缓存``，开发者可以使用任意一种，关于缓存详情请要看 ``doctrine`` 相关文档。

http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/caching.html