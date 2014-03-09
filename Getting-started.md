# Getting started

_If you have any question or suggestion regarding development, feel free to [leave me a message](https://github.com/inbox/new/Kobata)._

## Dependencies

 * Minecraft ([which version?](https://github.com/Kobata/inventory-tweaks/blob/master/README.md)) with [Minecraft Forge](http://files.minecraftforge.net/) installed
 * [Gradle](http://www.gradle.org/downloads)


## Building the mod

* **Command-line**: run `gradle build`. The jars will be packaged automatically and copied to build/libs.
* **Eclipse:**: Run `gradle eclipse` and import the generated project into your workspace.
* **IntelliJ IDEA 12**: Run `gradle idea` and open the generated project.
* **IntelliJ IDEA 13**: Import the `build.gradle` file as a project.

## You're now ready for modding!

You're welcome to fork this repository ; feel free to do whatever you want as long as you respect the license requirements and the [Minecraft's terms](http://www.minecraft.net/copyright.jsp). If you're looking for how to help, why not check the issue list?

A few more info:

 * Add `-Dfml.coreMods.load=invtweaks.forge.asm.FMLPlugin` to the **VM** options to run in an IDE
 * You can enable verbose logging by adding a "DEBUG" rule in *InvTweaksConfig.txt*.
 * The algorithms are probably not trivial to understand, so if you're interested in having some documentation about how it works, please contact me, and I'll write something on this wiki. Meanwhile, there are a few comments to help.