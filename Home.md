# Developer help

_In you have any question or suggestion regarding development, feel free to [leave me a message](https://github.com/inbox/new/Jimeowan)._

## Dependencies

This repository doesn't include any third party code, so in order to compile the current version of this mod, the following is needed:

 * Minecraft *Beta 1.8.1*
 * [ModLoader](http://www.minecraftforum.net/topic/75440-v181-risugamis-mods-everything-updated/)
 * [Maven](http://maven.apache.org/download.html#Maven_2.2.1) & [Ant](http://ant.apache.org/bindownload.cgi) _(recommended)_

Indeed [I'm not using the Minecraft Coder Pack](wiki/Y U No Use MCP).

## Compiling the mod

### With Maven & Ant

Clone the repository anywhere, then run `mvn clean install`. The Ant script will build the Jar and deploy it to your Minecraft folder (...only if you're on Windows, feel free to improve the script).

### Manually

Clone the repository anywhere, then build the sources using the tool of your choice. You'll have then to manually package the files as a Jar or Zip and deploy the archive to your Minecraft `mods` folder.

## Developing

 * You can enable verbose logging by adding a "DEBUG" rule in *InvTweaksConfig.txt*.
 * The algorithms are probably not very easy to understand, but if you're interested in having some documentation about how it works, please contact me, and I'll write something on this wiki. Meanwhile, there are a few comments to help.

## Contribute

You're welcome to fork this repository ; feel free to do whatever you want as long as you respect the license requirements and the [Minecraft's terms][6]. If you're looking for how to help, why not check the issue list?

[1]: http://www.minecraft.net/
[2]: http://mojang.com/
[3]: http://wan.ka.free.fr/?invtweaks
[4]: http://www.minecraftforum.net/viewtopic.php?t=80246
[5]: http://mcp.ocean-labs.de/index.php/MCP_Releases
[6]: http://www.minecraft.net/copyright.jsp