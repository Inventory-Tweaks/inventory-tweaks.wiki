# Getting started

_If you have any question or suggestion regarding development, feel free to [leave me a message](https://github.com/inbox/new/Kobata)._

## Dependencies

 * Minecraft ([which version?](https://github.com/Kobata/inventory-tweaks/blob/master/README.md)) with [Minecraft Forge](http://files.minecraftforge.net/) installed
 * [Apache Ant](http://ant.apache.org/bindownload.cgi) _(recommended)_


## Building the mod

* **With Ant**: run `ant dist`. The Zip will be packaged automatically and copied to build/out.
* **Manually**: Copy the source files into a Forge MCP src, run recompile.bat/sh and reobfuscahe_srg.bat/sh. Copy the output from rebof/ into a zip file along with the extra non-.java files.

## You're now ready for modding!

You're welcome to fork this repository ; feel free to do whatever you want as long as you respect the license requirements and the [Minecraft's terms](http://www.minecraft.net/copyright.jsp). If you're looking for how to help, why not check the issue list?

A few more info:

 * You can enable verbose logging by adding a "DEBUG" rule in *InvTweaksConfig.txt*.
 * The algorithms are probably not trivial to understand, so if you're interested in having some documentation about how it works, please contact me, and I'll write something on this wiki. Meanwhile, there are a few comments to help.