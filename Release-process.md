# Release process

0. **Update the mod files**
    * Mod version (`InvTweaksConst.MOD_VERSION`, `mcmod.info`, `build.properties` & `docs/conf.py`)
    * Tree version, if the tree changed significantly (`DefaultTree.dat` & `InvTweaksConst.TREE_VERSION`)
    * Changelog (`docs/changelog.txt`)
0. **Run `gradle build`**
0. **Quick test from a clean Minecraft install**
0. **Update the documentation**
    * User doc
    * Download link (`docs/download.txt`) *Need a better way of doing this, as direct link isn't known -- link to CF files page?*
    * Make Read the docs build the documentation for the previous version
0. **Update the repository**
    * Commit all changes
    * Tag the version
    * Set the `release` branch to the `develop` head
0. **Push everything above at once to trigger build with correct version number & docs**
0. **Update [forum thread](http://www.minecraftforum.net/topic/1720872-)** and Curseforge file changelog
    * Announcement (OP + new post)
    * Download link
    * Changelog & known issues
0. **Update Minecraft wiki**
    * [Mods](http://minecraft.gamepedia.com/Mods) | [Aesthetic section](http://minecraft.gamepedia.com/Aesthetic)
    * [Mods/Inventory Tweaks](http://minecraft.gamepedia.com/Mods/Inventory_Tweaks)