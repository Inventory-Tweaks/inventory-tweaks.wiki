# Release process

0. **Update the mod files**
    * Mod version (`InvTweaksConst.MOD_VERSION`, `mcmod.info`, `build.properties` & `docs/conf.py`)
    * Tree version, if the tree changed significantly (`DefaultTree.dat` & `InvTweaksConst.TREE_VERSION`)
    * Changelog (`docs/changelog.txt`)
0. **Run `ant dist`**
0. **Quick test from a clean Minecraft install**
0. **Upload the jar on mediafire**
0. **Update the documentation**
    * User doc
    * Download link (`docs/download.txt`)
    * Make Read the docs build the documentation for the previous version
0. **Update the repository**
    * Commit all changes
    * Tag the version
    * Set the `release` branch to the `develop` head
    * Push
0. **Update [forum thread](http://www.minecraftforum.net/topic/323444-)**
    * Announcement (OP + new post)
    * Download link
    * Changelog & known issues
0. **Update Minecraft wiki**
    * [Mods](http://www.minecraftwiki.net/wiki/Mods)
    * [Mods/Inventory Tweaks](http://www.minecraftwiki.net/wiki/Mods/Inventory_Tweaks)