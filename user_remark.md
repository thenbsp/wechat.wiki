### 修改用户注备

```php
use Thenbsp\Wechat\User\Remark;

$remark = new Remark($accessToken);

try {
    $remark->update('oWY-5jjLjo7pYUK86JPpwvcnF2Js', '张三');
} catch (\Exception $e) {
    exit($e->getMessage());
}
```