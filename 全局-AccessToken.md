### 获取 AccessToken

AccessToken 是公众号的全局唯一接口调用凭据，通过公众号 appid 和 appsecret 获取。

```php
use Thenbsp\Wechat\Wechat\AccessToken;

$accessToken = new AccessToken('appid', 'appsecret');

var_dump($accessToken->getTokenResponse());
```

以上结果将返回：

```php
{
    "access_token": "GNM_OG2AIm9CyaYQIAe5EhJNek0BV_50raQLXx0KdxbRtZd2AyQ200XlTENW85LxZrvF1ct0ydO_e3oN7swpgZD9HvV7Uom3uYQBwC1nYM7pT6PUC_mgIWVkFeuVzex2KWRhAJADAd",
    "expires_in": 7200
}
```