BukkitPE can be extended, plain BukkitPE isn't that fun. That's why you need plugins. There are certain things you need to know if you want to learn the Plugin API.

You would need to learn PHP, before starting learning BukkitPE API

Simple plugin to send message to player on join.

```<?php

namespace JoinMessage;

use BukkitPE\plugin\PluginBase;
use BukkitPE\event\Listener;
use BukkitPE\event\player\PlayerJoinEvent;

class Events extends PluginBase implements Listener{

public function onEnable() {
$this->getServer()->getPluginManager()->registerEvents($this, $this);
}

public function onJoin(PlayerJoinEvent $event){

$event->getPlayer->sendMessage("Welcome to my server");
}
}
```
If you need more help remember that you can always ask on the Forums.