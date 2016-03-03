### 业务流程

1. 检测业务中的会话状态（检测登录），如果会话中已包含用户信息（已登录）则直接到步骤 5，否则步骤 2
2. 如果当前没有会话（还没有登录），则跳转到授权页
3. 用户同意授权，页面将自动跳转至回调（callback）页并带上 code
4. 通过 ``code`` 换取 ``AccessToken``，通过 ``AccessToken`` 获取用户信息并存入会话。
5. 跳转至最终业务页面

### 网页授权

网页授权机制有两种 ``scope`` 类型： ``snsapi_base`` 和 ``snsapi_userinfo``，以 ``snsapi_base`` 发起的网页授权，不需要用户手动同意，但只能获取到 ``openid``，相反，以 ``snsapi_userinfo`` 发起的授权，需要用户后动同意，同意后可获取用户的 ``openid``, 昵称，头像，性别， 所在的等信息。

```php
use Thenbsp\Wechat\OAuth\Client;

$client = new Client('appid', 'appsecret');

if( !isset($_GET['code']) ) {
    header('Location: '.$client->getAuthorizeUrl());
}

$accessToken = $client->getAccessToken($_GET['code']);
```

> 微信网页授权需要在公众号后台设置回调域名。

### 获取用户信息

注意，这里是用户授权后所获取的 ``AccessToken``，不是全局 ``AccessToken``。

```php
$userinfo = $client->getUserinfo($accessToken);

// 微信昵称
var_dump($userinfo['nickname']);
// 全部信息
var_dump($userinfo->toArray());
```

### 指定 scope

```php
$client->setScope('snsapi_userinfo');
```

### 指定 callback
```php
$client->setRedirectUri('http://example.com/callback.php');
```

### 过滤微信昵称中的表情（不过滤 HTML 符号）

```php
use Thenbsp\Wechat\Bridge\Util;

var_dump(Util::filterNickname($userinfo['nickname']));
```