### 共享收货地址组件

```php
use Thenbsp\Wechat\OAuth\Client;
use Thenbsp\Wechat\Payment\Address\ConfigGenerator;

$client = new Client('appid', 'appsecret');

if( !isset($_GET['code']) ) {
    header('Location: '.$client->getAuthorizeUrl());
}

$accessToken = $client->getAccessToken($_GET['code']);

$config = new ConfigGenerator($accessToken);
```

Javascript

```javascript
<script>
var getAddress = function() {
    if( typeof WeixinJSBridge === 'undefined' ) {
        alert('请在微信在打开页面！');
        return false;
    }
    WeixinJSBridge.invoke('editAddress', <?php echo $config; ?>, function(res) {
        switch(res.err_msg) {
            case 'edit_address:ok':
                document.getElementById('name').innerHTML = res.userName;
                document.getElementById('mobile').innerHTML = res.telNumber;
                document.getElementById('provice').innerHTML = res.proviceFirstStageName;
                document.getElementById('city').innerHTML = res.addressCitySecondStageName;
                document.getElementById('address').innerHTML = res.addressDetailInfo;
                document.getElementById('postalCode').innerHTML = res.addressPostalCode;
                document.getElementById('nationalCode').innerHTML = res.nationalCode;
                break;
            case 'edit_address:fail':
                alert('获取编辑收货地址失败！');
                break;
            case 'edit_address:cancel':
                alert('您已取消获取地址！');
                break;
            default:
                alert(JSON.stringify(res));
                break;
        }
    });
}
</script>
```

HTML

```php
<button type="button" onclick="getAddress()" style="font-size:16px;height:38px;">选择收货地址</button>

<ul>
<li><strong>姓名：</strong><span id="name"></span></li>
<li><strong>手机：</strong><span id="mobile"></span></li>
<li><strong>省份：</strong><span id="provice"></span></li>
<li><strong>城市：</strong><span id="city"></span></li>
<li><strong>详细地址：</strong><span id="address"></span></li>
<li><strong>邮政编码：</strong><span id="postalCode"></span></li>
<li><strong>收货地址国家码：</strong><span id="nationalCode"></span></li>
</ul>
```