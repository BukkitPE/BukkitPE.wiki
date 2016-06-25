BukkitPE can be extended, plain BukkitPE isn't that fun. That's why you need plugins. There are certain things you need to know if you want to learn the Plugin API.

You would need to learn java, before starting learning BukkitPE API

###Example syntax:

import net.bukkitpe.functionyouwant
class main extends listener{
function onfunctiontriggered{
    net.bukkitpe.function();
}
}


### Plugin.yml should look like this:

name: SamplePlugin
author: AndreTheGamer
description: Sends message to player
main: SamplePlugin.Main
version: "1.0.0"
api: ["1.0.0"]

Folder format should look like this
![](https://i.gyazo.com/9579d9f51c42b615b1f9158de64f17fe.png)

### Compiling to a jar
To compile this to a .jar file use [circleci.com](circle ci)
If you need more help remember that you can always ask on the Forums.