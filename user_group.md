### 获取全部分组

```php
use Thenbsp\Wechat\User\Group;

$group = new Group($accessToken);

try {
    $response = $group->query();
} catch (\Exception $e) {
    exit($e->getMessage());
}

var_dump($response->toArray());
```

### 创建分组

```php
$group->create('测试分组');
```

### 修改分组名称

```php
$group->update(103, '新名称');
```

### 删除分组

```php
$group->delete(103);
```

### 查询用户所在分组

```php
$response = $group->queryUserGroup('oWY-5jjLjo7pYUK86JPpwvcnF2Js');
```

### 移动用户分组

```php
$group->updateUserGroup('oWY-5jjLjo7pYUK86JPpwvcnF2Js', 104);
```