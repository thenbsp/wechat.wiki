### 生成 Jsapi 配置文件

生成 ``Jsapi`` 配置文件需要 ``Jsapi Ticket``，而获取 ``Jsapi Ticket`` 需要全局 ``AccessToken``，因此需要注入全局 ``AccessToken``，``Jsapi Ticket`` 目前有效期为 ``7200`` 秒，我们需要注入缓存将它缓存到本地：

```php
use Thenbsp\Wechat\Wechat\Jsapi;

$jsapi = new Jsapi($accessToken);
$jsapi->setCache($cache);
```

### 注入接口权限

```php

$jsapi
    ->addApi('onMenuShareTimeline')
    ->addApi('onMenuShareAppMessage');

```

也可以使用数组：

```php
$jsapi->addApi(array('onMenuShareTimeline', 'onMenuShareAppMessage'));
```

### 开启调用模式

```php
$jsapi->enableDebug();
```

### 生成配置

返回 json：

```php
$json = $jsapi->getConfig();
```

返回 array：

```php
$array = $jsapi->getConfig(true);
```

### 将配置注入到 Jssdk

```html
<script src="http://res.wx.qq.com/open/js/jweixin-1.0.0.js"></script>
<script>
wx.config(<?php echo $jsapi; ?>);
</script>
```