### 描码支付（永久模式）

```php
use Thenbsp\Wechat\Payment\Qrcode\Forever;

// 产品（或订单）ID
$productId = date('YmdHis').mt_rand(10000, 99999);

// 获取支付链接
$qrcode = new Forever('appid', 'mch_id', 'key');

// 为 $productId 生成二维码，当用户扫码时，会根据这个 $productId 去响应订单。
$payurl = $qrcode->getPayurl($productId);
```

HTML

> 示例中使用的在线二维码生成工具，实际应用中可使用第三方包生成二维码。

```php
<img src="http://qr.liantu.com/api.php?&bg=ffffff&fg=000000&text=<?php echo $payurl; ?>" />
```

### 响应订单

```php
use Thenbsp\Wechat\Payment\Unifiedorder;
use Thenbsp\Wechat\Payment\Qrcode\ForeverCallback;

$callback = new ForeverCallback();

if( !$callback->containsKey('product_id') ) {
    $callback->fail('Invalid Request');
}

$unifiedorder = new Unifiedorder('appid', 'mch_id', 'key');
$unifiedorder->set('body',          '微信支付测试商品');
$unifiedorder->set('total_fee',     1);
$unifiedorder->set('openid',        'OPENID');
$unifiedorder->set('out_trade_no',  date('YmdHis').mt_rand(10000, 99999));
$unifiedorder->set('notify_url',    'http://example.com/your-notify.php');

$callback->success($unifiedorder);
```

### 调试 Request
```php
use Symfony\Component\HttpFoundation\Request;
use Thenbsp\Wechat\Payment\Qrcode\ForeverCallback;

// 创建 Request 对象
$request = Request::createFromGlobals();

// 输出到日志
$logger->debug($request->getContent());

// 指定 Request
$callback = new ForeverCallback($request);
```