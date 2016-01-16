# Getting started

_If you have any question or suggestion regarding development, feel free to [leave me a message](https://github.com/inbox/new/Kobata)._

## Dependencies
 * [Gradle](http://www.gradle.org/downloads)

## Building the mod
* **To get Minecraft/MCForge source**: run `gradlew setupDecompWorkspace` before doing anything else. Re-run if the target Forge/MC version has changed.
* **Command-line**: run `gradlew build`. The jars will be packaged automatically and copied to build/libs.
* **Eclipse**: Run `gradlew eclipse` and import the generated project into your workspace.
* **IntelliJ IDEA 12**: Run `gradlew idea` and open the generated project.
* **IntelliJ IDEA 13**: Import the `build.gradle` file as a project.

## You're now ready for modding!

You're welcome to fork this repository ; feel free to do whatever you want as long as you respect the license requirements and the [Minecraft's terms](http://www.minecraft.net/copyright.jsp). If you're looking for how to help, why not check the [issue list](https://github.com/Inventory-Tweaks/inventory-tweaks/issues)? Many of the [enhancements](https://github.com/Inventory-Tweaks/inventory-tweaks/labels/enhancement) could benefit from example implementations or other proposals on how they should be implemented.

A few more info:

 * If the sorting buttons don't appear, add `-Dfml.coreMods.load=invtweaks.forge.asm.FMLPlugin` to the **VM** options to run in an IDE
 * You can enable verbose logging by adding a "DEBUG" rule in *InvTweaksConfig.txt*.
 * The algorithms are probably not trivial to understand, so if you're interested in having some documentation about how it works, please contact me, and I'll write something on this wiki. Meanwhile, there are a few comments to help.