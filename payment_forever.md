### 描码支付（永久模式）

```php
use Thenbsp\Wechat\Payment\Qrcode\Forever;

// 产品（或订单）ID
$productId = date('YmdHis').mt_rand(10000, 99999);

// 获取支付链接
$qrcode = new Forever('appid', 'mch_id', 'key');
$payurl = $qrcode->getPayurl($productId);
```

HTML

> 示例中使用的在线二维码生成工具，实际应用中可使用第三方包生成二维码。

```php
<img src="http://qr.liantu.com/api.php?&bg=ffffff&fg=000000&text=<?php echo $payurl; ?>" />
```