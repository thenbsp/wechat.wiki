### 查询菜单

```php
use Thenbsp\Wechat\Menu\Query;

$query = new Query($accessToken);
$result = $query->doQuery();

print_r($result ->toArray());
```