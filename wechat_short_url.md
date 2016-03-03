### 生成短链接

开发者用于生成二维码的原链接（商品、支付二维码等）太长导致扫码速度和成功率下降，将原长链接通过此接口转成短链接再生成二维码将大大提升扫码速度和成功率。

```php
use Thenbsp\Wechat\Wechat\ShortUrl;

$shortUrl = new ShortUrl($accessToken);

var_dump($shortUrl->getShortUrl('http://mp.weixin.qq.com/wiki/'));
```