### 获取 AccessToken

AccessToken 是公众号的全局唯一接口调用凭据，通过公众号 appid 和 appsecret 获取。

```php
use Thenbsp\Wechat\Wechat\AccessToken;

$accessToken = new AccessToken('appid', 'appsecret');

// getTokenString 方法返回 access_token 字段（字符型）
var_dump($accessToken->getTokenString());
```