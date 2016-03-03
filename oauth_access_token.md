### 用户 AccessToken

用户 ``AccessToken`` 是通过网页授权所获取的用户接口调用凭证，有效期为 ``7200`` 秒，过期后可通过 ``refresh_token`` 来刷新。

```php
use Thenbsp\Wechat\OAuth\Client;

$client = new Client('appid', 'appsecret');

if( !isset($_GET['code']) ) {
    header('Location: '.$client->getAuthorizeUrl());
}

$accessToken = $client->getAccessToken($_GET['code']);
```

### 检测 AccessToken 是否有效

```php
var_dump($accessToken->isValid());
```
### 刷新 AccessToken

```php
if( !$accessToken->isValid() ) {
    $accessToken->refresh();
}

var_dump($accessToken->toArray());
```

### 获取用户信息

```php
$userinfo = $accessToken->getUser();

var_dump($userinfo->toArray());
```