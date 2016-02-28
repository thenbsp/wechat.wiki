### 获取 AccessToken

AccessToken 是公众号的全局唯一接口调用凭据，通过公众号 appid 和 appsecret 获取，AccessToken::getTokenString() 方法将返回 AccessToken 字符串。

```php
use Thenbsp\Wechat\Wechat\AccessToken;

$accessToken = new AccessToken('appid', 'appsecret');

var_dump($accessToken->getTokenString());
```