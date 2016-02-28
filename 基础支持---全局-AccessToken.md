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

``AccessToken`` 的有效期目前为 7200 秒，重复获取将导致上次获取的 ``AccessToken`` 失效，因此我们需要将它缓存到本地，在下面演示中，我们使用了 doctrine 的文件缓存：

```php
use Thenbsp\Wechat\Wechat\AccessToken;
use Doctrine\Common\Cache\FilesystemCache;

$cacheDriver = new FilesystemCache('./cacheDir');

$accessToken = new AccessToken('appid', 'appsecret');
$accessToken->setCache($cacheDriver);

var_dump($accessToken->getTokenString());
```

doctrine 包含 文件缓存、APC 缓存、Memcached 缓存、Redis 缓存，开发者可以使用任意一种：

APC 缓存：

```php
use Doctrine\Common\Cache\ApcCache;

$cacheDriver = new ApcCache();
```

Memcache 缓存：

```php
use Doctrine\Common\Cache\MemcacheCache;

$memcache = new Memcache();
$memcache->connect('127.0.0.1', 11211);

$cacheDriver = new MemcacheCache();
$cacheDriver->setMemcache($memcache);
```

Memcached 缓存：

```php
use Doctrine\Common\Cache\MemcachedCache;

$memcached = new Memcached();
$memcached->addServer('127.0.0.1', 11211);

$cacheDriver = new MemcachedCache();
$cacheDriver->setMemcached($memcached);
```

Xcache 缓存：

```php
use Doctrine\Common\Cache\XcacheCache;

$cacheDriver = new XcacheCache();
```
