# 1.2.8
- Fix removing a Wayfinder without killing it and prevent journey completion without an owner
- Fix journey distance calculations used for adventure progress
- Prevent canceled or outdated biome searches from restarting a journey
- Move from AccessWidener to ClassTweaker and Require Fabric Loader 0.19.0 or newer

# 1.2.7
- Set Entity Type to Creature

# 1.2.6
- Fix Wayfinder Despawning

# 1.2.5
- Change Wayfinder Shrine weight from 2 to 1 to reduce the number of shrines that spawn in villages

# 1.2.4
- Remove use of Deprecated Brain#provider method

# 1.2.3
- Fix Wayfinder Heart Item showing full lang key instead of translated text in the Wayfinder Locator GUI
- Fix Missing Texture in Advancement Menu

# 1.2.2
- Fix Fabric AW Not injecting causing Crashes

# 1.2.1
- Major Jar Building Overhaul
- Texture Compression

# 1.2.0
- Major Internal Refactoring to better Match Minecraft's package structure
- Remove TELEPORT_TO_OWNER Config option 
- Add Spawn Egg Texture

# 1.1.0
- Rewrite Village Shrine Generation logic to move away from buggy Mixin placement
  - Now we add to the Village's House Structure Pool instead of trying to place the Shrine ourselves, which should fix a lot of the issues with Shrines not generating properly
  - However, this does mean that we no longer are attempting to spawn a single shrine in every village, it is now possible for some villages to spawn with zero shrines, and some might spawn with multiple shrines, but overall this should lead to a more consistent shrine generation across all villages
- Remove SCARED_PROJECTILE_MOB_DISTANCE config option as it is unused due to the usage of Vanilla's Sensor for detecting nearby mobs

# 1.0.1
- Teleport to Owner during Journey if they get too far away
- Automatically Sit when Owner is Offline, Sleeping or Dying

# 1.0.0
- First non-beta release
- Complete Rewrite of Wayfinder logic to use minecraft's Brain and AI systems
- Lots of other fixes and adjustments

# 1.0.2-Beta
- Make some advancements visible
- Decrease amount of journeys for each adventure advancement
- Exclude biomes in #c:hidden_from_locator_selection tag from Wayfinder Locator Selection GUI

# 1.0.1-Beta
- Add Boundless Exploration Advancement
- Add Sweet Dreams Music Disc as Reward for completing Ultimate Adventurer
- Add Ambient Sound Subtitle
- Add Support for Oh The Biomes We've Gone Villages
- Update Wayfinder Heart Block and Wayfinder textures
- Add German Translations (de_de)

# 1.0.0-Beta
- Initial release
- Expect Bugs, Please report them on our GitHub page  