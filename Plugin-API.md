BukkitPE can be extended, plain BukkitPE isn't that fun. That's why you need plugins. There are certain things you need to know if you want to learn the Plugin API.

You would need to learn PHP, before starting learning BukkitPE API

Example of a Simple plugin to send message to player on Join!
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
### Plugin.yml should look like this:
```
name: SamplePlugin
author: AndreTheGamer
description: Sends message to player
main: SamplePlugin\Main
version: 1..0.0
api: 1.0.0
```
Folder format should look like this
![](https://i.gyazo.com/9579d9f51c42b615b1f9158de64f17fe.png)

Now load that plugin, make sure you have BukkitPE DevTools installed, Download it [Here](https://github.com/BukkitPE/DevTools/)
If you need more help remember that you can always ask on the Forums.