# Compatibility Issues

## ImmediatelyFast

When this mod is installed alongside ImmediatelyFast, it can cause the high-transparency parts of the item background textures rendered in the hotbar to disappear. This results in the item background textures on the hotbar appearing only three-quarters of their original size when using default textures. However, the rendering of item backgrounds within the GUI remains unaffected.

Disabling the ImmediatelyFast HUD batching feature will restore normal functionality.

## EMI

When this mod is installed alongside EMI, the "Batch Processing" feature of EMI will cause a large number of items in the EMI tab to not render their item backgrounds.   
Disabling the "batch processing" feature of EMI will restore normal functionality.

## zeta (fixed in 1201.9.2)

When this mod is installed alongside zeta, it can cause the game to crash during the loading phase due to a null pointer exception.   
This issue has been fixed in version 1201.9.2-fix. Upgrading the rarity core to a version later than 1201.9.2-fix will resolve the issue.

## Sinytra Connector and certain Fabric Mods (attempted to be fixed after 1201.9.2-fix2)

It is currently known that when certain mods are installed alongside Sinytra Connector, they modify the API for obtaining the original rarity of items, indirectly causing the rarity core to crash;   
This mod has added a more comprehensive detection mechanism in version 1201.9.2-fix2. If the API is unavailable, the vanilla rarity conversion feature will be forcibly disabled to prevent crashes;   
Currently, the author is unable to reproduce the issue. If you can identify which mods are causing the problem, please promptly provide feedback to the author.