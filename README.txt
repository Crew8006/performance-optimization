Performance Optimization for F1 Manager 2024
============================================

WHAT THIS IS
This is an addon for Swofty Launcher. Turn it on in the Library and press Play.
A small pak file goes into the game's Saved/Paks folder. It makes the game's
own quality presets (Low, Medium, High, Ultra) use Unreal's lowest values.

You can pick Low or Very Low in the addon's settings in Swofty Launcher:
  Low       uses the lowest standard Unreal quality values.
  Very Low  also cuts shadows and scenery distance further.
Cars stay detailed up close, so they do not turn into low-detail blocks.
Cars, buildings, barriers, trees, crowd, and pit crew get simpler as they get
farther from the camera. Road and scenery textures also use lower detail.
Low also reduces anti-aliasing and cuts tire smoke, sparks, and other effects.
Very Low cuts effects, crowd detail, and scenery distance more, and sets
post-process anti-aliasing quality to 0. Anti-aliasing means edge smoothing.
Your display resolution, exposure, and frame rate limit stay as they are.

INSTALL
1. Open Swofty Launcher and pick F1 Manager 2024.
2. Go to Library, choose Install addon, and pick performance-optimization.zip.
3. Turn Performance Optimization on. Leave it in the list.
4. Pick Low or Very Low in its settings.
5. Press Play.

REMOVE
1. Turn Performance Optimization off in the Library, or uninstall it.
2. Press Play. Swofty removes its pak from Saved/Paks.

WHAT TO CHECK IN GAME
- Start a race weekend and look at the graphics. The in-game menu may still
  say Medium, High or Ultra. The picture should look like Low.
- If nothing changes, the game may not read DefaultScalability.ini from a pak
  on your build. Tell Crew8006 and include your game version.

STATUS
Version 1.1.0. Tested in F1 Manager 2024 through Swofty Launcher. Low and Very Low
both work, and the 3D world shows normally. Anti-aliasing quality is 1 in Low
and 0 in Very Low.

FILES
  swofty.json      addon details and the Low / Very Low choice
  icon.png         addon picture
  paks/LowGraphics_Low_P.pak
  paks/LowGraphics_VeryLow_P.pak
