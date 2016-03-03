### 查询菜单

```php
use Thenbsp\Wechat\Menu\Query;

$query = new Query($accessToken);

try {
    $response = $query->doQuery();
} catch (\Exception $e) {
    exit($e->getMessage());
}

print_r($response->toArray());
```