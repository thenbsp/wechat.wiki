### 被动回复消息

```php

use Thenbsp\Wechat\Event\Event;
use Thenbsp\Wechat\Message\Entity;
use Thenbsp\Wechat\Event\EventHandler;
use Thenbsp\Wechat\Event\EventListener;

$callable = function(Event $event) {

    $entity = new Entity\Text();
    $entity->setContent('你好！（接口测试回复消息）');

    $event->setResponse($entity);
};

$listener = new EventListener();
$listener->addListener(Event\Text::class, $callable);

$handler = new EventHandler();
$handler->handle($listener);
```

被动回复消息，可回复多种消息类型，具体请查看 [消息实体](https://github.com/thenbsp/wechat/wiki/message_entity)。