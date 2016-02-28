### 获取 AccessToken

``AccessToken`` 是公众号的全局唯一接口调用凭据，通过公众号 ``appid`` 和 ``appsecret`` 获取，下面代码中，``AccessToken::getTokenString()`` 方法将返回 ``AccessToken`` 字符串。

```php
use Thenbsp\Wechat\Wechat\AccessToken;

$accessToken = new AccessToken('appid', 'appsecret');

var_dump($accessToken->getTokenString());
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

``doctrine`` 包含多种缓存驱动，开发者可以自由选择：

- [文件缓存](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/caching.html)
- [APC](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/caching.html#apc)
- [Memcache](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/caching.html#memcache)
- [Memcached](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/caching.html#memcached)
- [Xcache](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/caching.html#xcache)
- [redis](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/caching.html#redis)

> 如果一个公众帐号在多个应用中使用，各自应用中都直接调用 API 将导致先获取的 AccessToken 失效（即使使用缓存也会失效），因此强列建议如果有多个应用使用同一个公众号，请部署一套中控服务器来管理 AccessToken。