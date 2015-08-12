> 以下方法还在规划中，还没有提交至 github。

### 一、配置公从号（商户）信息

$optionsResolver 在实际应用中一般以配置文件的形式存在，因此有必要将这些文件单独分离出来，不必在每次下单时去获取这些参数，并且该方法可满足在多个商户之间切换的需求：

```php
$optionsResolver = array(
    'appid' => 'you appid',
    'appsecret' => 'you appsecret',
    'mch_id' => 'you mch_id',
    'mch_key' => 'you mch_key',
    'notify_url' => notify_url_a.php'
);
```

### 二、配置商品信息

配置商品基本参数，这里如果出现和 $optionsResolver 相同的参数前者将会被覆盖，这种方式在有些情况下很有用，比如有一款特殊的商口需要通知另一个特定接口时，比如示列中的 notify_url 项：

```php
$unifiedorder = new Unifiedorder($optionsResolver);
$unifiedorder->body('iphone 6 plus');
$unifiedorder->out_trade_no(date('Y-m-dHis').mt_rand(10000, 99999));
$unifiedorder->total_fee('650000');    // 单位为 “分”
$unifiedorder->openid('Openid form session');
$unifiedorder->notify_url('notify_url_b.php');
```

### 三、获取统一下单响应结果

配置完统一下单接参数后，调用 getResponse() 方法将发起对 unifiedorder 接口的调用，响应结果将以 Object 的形式返回，如果接口调用出错，将抛出一个 UnifiedorderException 异常：

```php
try {
    $response = $unifiedorder->getResponse();
} catch (UnifiedorderException $e) {
    exit($e->getMessage());
}
var_dump($response);
```

### 备注：

在配置完统一直单的参数后，可以通过 getParams() 方法来查看当前参数是否正确（或缺少）：

```php
$params = $unifiedorder->getParams();
var_dump($params);
```

