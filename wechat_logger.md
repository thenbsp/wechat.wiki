
```php
use Monolog\Logger;
use Monolog\Handler\StreamHandler;

$logger = new Logger('channel_name');
$logger->pushHandler(new StreamHandler('./logs/wechat.txt', Logger::DEBUG));
```