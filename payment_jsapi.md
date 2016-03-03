### Jsapi 方式

```php
use Thenbsp\Wechat\Wechat\Jsapi;
use Thenbsp\Wechat\Payment\Unifiedorder;

/**
 * 生成 Jsapi 配置文件
 */
$jsapi = new Jsapi($accessToken);
$jsapi->setCache($cache);
$jsapi->addApi('chooseWXPay');

/**
 * 统一下单
 */
$unifiedorder = new Unifiedorder('appid', 'mch_id', 'key');
$unifiedorder->set('body',          '微信支付测试商品');
$unifiedorder->set('total_fee',     1);
$unifiedorder->set('openid',        'OPENID');
$unifiedorder->set('out_trade_no',  date('YmdHis').mt_rand(10000, 99999));
$unifiedorder->set('notify_url',    'http://example.com/your-notify.php');

/**
 * 生成 ChooseWXPay 配置文件
 */
$config = new PayChoose($unifiedorder);
```

Javascript

```javascript
<script src="http://res.wx.qq.com/open/js/jweixin-1.0.0.js"></script>
<script>
/**
 * 注入 Jsapi 配置
 */
wx.config(<?php echo $jsapi; ?>);

/**
 * 点击支付按款
 */
var WXPayment = function() {

    var config = <?php echo $config; ?>;

    config.success = function() {
        alert('支付成功！');
    }

    config.cancel = function() {
        alert('用户取消成功！');
    }

    wx.chooseWXPay(config);
}
</script>
```

HTML

```html
<button type="button" onclick="WXPayment()" style="font-size:16px;height:38px;">
支付 ￥<?php echo ($unifiedorder['total_fee'] / 100); ?> 元</button>
```