### 扫码登录

扫码登录机制和 [网页授权获取用户信息](https://github.com/thenbsp/wechat/wiki/oauth_client) 机制相同，都是采用 [OAuth2](http://oauth.net/2/) 授权机制，但稍不同于微信端网页授权，扫码登录授地址不同，并且所要需要在 [微信开放平台](https://open.weixin.qq.com/) 添加应用后获取 ``appid`` 和 ``appsecret``，注意此处不是公众号的 ``appid`` 和 ``appsecret``。

> 扫码登录需要在微信开放平台后台设置回调域名。

```php
use Thenbsp\Wechat\OAuth\Qrcode;

$client = new Qrcode('appid_from_open_weixin_qq_com', 'appsecret_from_open_weixin_qq_com');

if( !isset($_GET['code']) ) {
    header('Location: '.$client->getAuthorizeUrl());
}

$accessToken = $client->getAccessToken($_GET['code']);

var_dump($accessToken->toArray());
```

具体方法请查看 [网页授权获取用户信息](https://github.com/thenbsp/wechat/wiki/oauth_client)。