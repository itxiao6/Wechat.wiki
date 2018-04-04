### 查询菜单

```php
use Itxiao6\Wechat\Menu\Query;

$query = new Query($accessToken);

try {
    $response = $query->doQuery();
} catch (\Exception $e) {
    exit($e->getMessage());
}

print_r($response->toArray());
```