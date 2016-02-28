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

### 生成配置文件

``Jsapi::getConfig()`` 方法默认返回 ``JSON`` 字符串，可以直接传递给前端：

```php
$json = $jsapi->getConfig();
```

如果需要返回 ``array``，可将第二个参数设为 ``true``：

```php
$array = $jsapi->getConfig(true);
```

### 将配置注入到 Jssdk

前端 ``wx.config()`` 中可以直接输出 ``$jsapi`` 对象：

```html
<script src="http://res.wx.qq.com/open/js/jweixin-1.0.0.js"></script>
<script>
wx.config(<?php echo $jsapi; ?>);
</script>
```

> 如果弹出 {"errMsg": "config:ok"} 说明配置成功！