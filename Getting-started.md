# Getting started

_If you have any question or suggestion regarding development, feel free to [leave me a message](https://github.com/inbox/new/mkalam-alami)._

## Dependencies

 * Minecraft ([which version?](https://github.com/mkalam-alami/inventory-tweaks/blob/master/README.md)) with [ModLoader](http://www.minecraftforum.net/topic/75440-) installed (If you run in to build errors, make sure you have a clean jar with just ModLoader installed)
 * [Maven](http://maven.apache.org/download.html#Maven_2.2.1) _(recommended)_

Indeed [I'm not using the Minecraft Coder Pack](Y-U-No-Use-MCP).

## Configuring Eclipse

* File > Import > Existing Maven Projects
* Browse to the mod's root folder, select it and import it
* Done!

If you can't import Maven projects, either install the "m2e" Eclipse plugin, or download the latest version of Eclipse for Java.

## Building the mod

* **With Maven**: run `mvn clean install` (either in command line or from Eclipse). The Zip will be packaged automatically and deployed to your Minecraft folder.
* **Manually**: build the sources using the tool of your choice, just make sure to have all of Minecraft's Jars set as libraries. You'll have then to manually package the files as a Zip and deploy the archive to your Minecraft `mods` folder. If you're not sure how the files are supposed to be packaged, just [download the mod](http://wan.ka.free.fr/?invtweaks) and open it.

### If you get an "ArrayIndexOutOfBoundsException" while building

It seems like Eclipse doesn't like ModLoaderMP or the Forge API or something like that, so if it has troubles compiling the mod, you should:

1. Create a fresh version of minecraft.jar that only contains ModLoader
2. Do one of the following (as you prefer):
   * **(With Maven)** Replace your minecraft.jar with the new one
   * **(With Maven)** Edit the pom.xml dependencies accordingly ([like that](https://github.com/jcgreen99/inventory-tweaks/commit/2cd8155048d8cd723e9abcb9a2eca3c91fc9d1a0), except you should then avoid to commit this change).
   * **(Without Maven)** Use the new minecraft.jar as a library instead of the old one.

## You're now ready for modding!

You're welcome to fork this repository ; feel free to do whatever you want as long as you respect the license requirements and the [Minecraft's terms](http://www.minecraft.net/copyright.jsp). If you're looking for how to help, why not check the issue list?

A few more info:

 * You can enable verbose logging by adding a "DEBUG" rule in *InvTweaksConfig.txt*.
 * The algorithms are probably not trivial to understand, so if you're interested in having some documentation about how it works, please contact me, and I'll write something on this wiki. Meanwhile, there are a few comments to help.