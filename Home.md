# Developer help

_In you have any question or suggestion regarding development, feel free to [leave me a message](https://github.com/inbox/new/mkalam-alami)._

## Dependencies

 * Minecraft *1.0.0* with [ModLoader](http://www.minecraftforum.net/topic/75440-) installed
 * [Maven](http://maven.apache.org/download.html#Maven_2.2.1) _(recommended)_

Indeed [I'm not using the Minecraft Coder Pack](wiki/Y U No Use MCP).

## Building the mod

* **With Maven**: run `mvn clean install`. The Zip will be packaged automatically and deployed to your Minecraft folder.
* **Manually**: build the sources using the tool of your choice, just make sure to have all of Minecraft's Jars on your classpath. You'll have then to manually package the files as a Zip and deploy the archive to your Minecraft `mods` folder. If you're not sure how the files are supposed to be packaged, just [download the mod](http://wan.ka.free.fr/?invtweaks) and open it.

## Developing

You're welcome to fork this repository ; feel free to do whatever you want as long as you respect the license requirements and the [Minecraft's terms][6]. If you're looking for how to help, why not check the issue list?

A few more info:

 * You can enable verbose logging by adding a "DEBUG" rule in *InvTweaksConfig.txt*.
 * The algorithms are probably not trivial to understand, so if you're interested in having some documentation about how it works, please contact me, and I'll write something on this wiki. Meanwhile, there are a few comments to help.

## Other pages

* [[Release process]]

[1]: http://www.minecraft.net/
[2]: http://mojang.com/
[3]: http://wan.ka.free.fr/?invtweaks
[4]: http://www.minecraftforum.net/viewtopic.php?t=80246
[5]: http://mcp.ocean-labs.de/index.php/MCP_Releases
[6]: http://www.minecraft.net/copyright.jsp