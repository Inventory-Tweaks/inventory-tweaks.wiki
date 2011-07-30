# Dependencies

This repository doesn't include any third party code, so in order to compile the current version of this mod, the following is needed:

 * Minecraft's `minecraft.jar` (version *Beta 1.7_01, 1.7.2 or 1.7.3*)
 * [ModLoader][4]
 * [Minecraft Coder Pack](http://mcp.ocean-labs.de/index.php/MCP_Releases)  (version *4.2 or 4.3*)

# Compiling the mod

I set up two versions of a class named `InventoryTweaksObf`: I switch between them when I use MCP and when I don't. This is made so that updates are easier and faster when a new version of Minecraft comes out.

     Currently, the mod uses MCP 4.2, so only the "With MCP" section is relevant.

## With MCP

Clone the repository to  the `src` folder of MCP, it should then be ready for compilation. You will also have to copy `DefaultConfig.dat` and `DefaultTree.dat` (found in `src/minecraft/net/invtweaks`) to the `bin/minecraft/net/invtweaks` folder, or else the mod will fail to generate the configuration files.

## Without MCP

After building the sources however you want, you can either move them directly to the `minecraft.jar` file, or ZIP them the same way the mod is packaged, then put the archive in the `mods` folder. Don't forget to copy `DefaultConfig.dat` and `DefaultTree.dat` (found in `src/minecraft/net/invtweaks`) with the files, or else the mod will fail to generate the configuration files.

# Developing

 * You can enable verbose logging by adding a "DEBUG" rule in *InvTweaksConfig.txt*.
 * The sorting algorithm is probably not very easy to understand, but if you're interested in having some documentation about how it works, please contact me, and I'll write something on this wiki. Meanwhile, there is already a few comments to help.

# Contribute

You're welcome to fork this repository ; feel free to do whatever you want as long as you respect the license requirements and the [Minecraft's terms][6]. If you're looking for how to help, why not check the issue list?

[1]: http://www.minecraft.net/
[2]: http://mojang.com/
[3]: http://wan.ka.free.fr/?invtweaks
[4]: http://www.minecraftforum.net/viewtopic.php?t=80246
[5]: http://mcp.ocean-labs.de/index.php/MCP_Releases
[6]: http://www.minecraft.net/copyright.jsp