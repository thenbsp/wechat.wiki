### 删除菜单

```php
use Thenbsp\Wechat\Menu\Delete;

$delete = new Delete($accessToken);

try {
    $delete->doDelete();
} catch (\Exception $e) {
    exit($e->getMessage());
}

var_dump('菜单删除建成功');
```