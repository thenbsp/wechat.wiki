### 获取 AccessToken

``AccessToken`` 是公众号的全局唯一接口调用凭据，通过公众号 ``appid`` 和 ``appsecret`` 获取，下面代码中，``AccessToken::getTokenString()`` 方法将返回 ``AccessToken`` 字符串。

```php
use Thenbsp\Wechat\Wechat\AccessToken;

$accessToken = new AccessToken('appid', 'appsecret');

var_dump($accessToken->getTokenString());
```

### 缓存 AccessToken

``AccessToken`` 的有效期目前为 7200 秒，重复获取将导致上次获取的 ``AccessToken`` 失效，因此我们需要将它缓存到本地：

```php
use Thenbsp\Wechat\Wechat\AccessToken;
use Doctrine\Common\Cache\FilesystemCache;

$cache = new FilesystemCache('./cacheDir');

$accessToken = new AccessToken('appid', 'appsecret');
$accessToken->setCache($cache);

var_dump($accessToken->getTokenString());
```