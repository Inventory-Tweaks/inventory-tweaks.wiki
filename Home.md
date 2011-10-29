# Developer help

_In you have any question or suggestion regarding development, feel free to [leave me a message](https://github.com/inbox/new/Jimeowan)._

## Dependencies

This repository doesn't include any third party code, so in order to compile the mod, the following is needed:

 * Minecraft *Beta 1.8.1* with [ModLoader](http://www.minecraftforum.net/topic/75440-v181-risugamis-mods-everything-updated/) installed
 * [Maven](http://maven.apache.org/download.html#Maven_2.2.1) & [Ant](http://ant.apache.org/bindownload.cgi) _(recommended)_

Indeed [I'm not using the Minecraft Coder Pack](wiki/Y U No Use MCP).

## Building the mod

* **With Maven & Ant**: run `mvn clean install`. The Ant script will build the Jar and deploy it to your Minecraft folder (...only if you're on Windows, feel free to improve the script).
* **Manually**: build the sources using the tool of your choice ; you'll have then to manually package the files as a Jar or Zip and deploy the archive to your Minecraft `mods` folder. Open a built version of the mod if you're not sure how the files are supposed to be packaged.

## Developing

You're welcome to fork this repository ; feel free to do whatever you want as long as you respect the license requirements and the [Minecraft's terms][6]. If you're looking for how to help, why not check the issue list?

A few more info:

 * You can enable verbose logging by adding a "DEBUG" rule in *InvTweaksConfig.txt*.
 * The algorithms are probably not very easy to understand, but if you're interested in having some documentation about how it works, please contact me, and I'll write something on this wiki. Meanwhile, there are a few comments to help.

## Other pages

* [[Release process]]

[1]: http://www.minecraft.net/
[2]: http://mojang.com/
[3]: http://wan.ka.free.fr/?invtweaks
[4]: http://www.minecraftforum.net/viewtopic.php?t=80246
[5]: http://mcp.ocean-labs.de/index.php/MCP_Releases
[6]: http://www.minecraft.net/copyright.jsp