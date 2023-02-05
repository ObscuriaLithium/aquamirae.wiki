## Upcoming Update 6
#### General
- **The animation library has been completely rewritten. Added support for multiple uses of animation presets, different interpolation methods, death animations, toggling idle/movement animations and controlling animations with commands.**
- Fixed a bug where animation keyframes didn't have a smooth transition with some shaders.
- Some code structure improvements.

#### Gameplay
- **Added maps with Ship, Outpost and Shelter locations.**
- Treasure Pouch now has a 10% chance to generate a map pointing to the nearest ship or outpost.
- Cornelia is guaranteed to drop a map pointing to the nearest Shelter.
- To apply the Rune, you now need to hover it at an item in your inventory and right-click.

#### Mobs
- Fixed a bug where Cornelia wouldn't turn towards her target while levitating.
- Added Death animation for Cornelia.
- Added Idle-Levitation animation for Cornelia.
- Eel Roar now knocks back all nearby creatures, not just the target.

## Patch 5.6
- The temperature of the Deep Frozen Ocean has been changed. Now it's snowing.
- Added config option for Cornelia's ability to spin targets around her.
- **Added Spanish, Polish, Portuguese and Turkish translations.**
- Simplified translation format.

## Patch 5.5
- Added missing blank.nbt structure.
- Some translations keys changed.
- **Added Traditional Chinese translation.**

## Patch 5.4
- getPosition(float) methods replaced with position().
- Mixins priority changes.
- Cornelia's cleave attack now deals area damage.
- New VFX for Cornelia and Eel.
- Added missing items tags.
- **Added Korean and Simplified Chinese translations.**

## Patches 5.1 - 5.3
- Configured Forge Update Checker.
- Fixed missing armor textures.
- Fixed Eel knockback resistance.
- Improved mobs spawn rules.
- Improved oxygelium generation spread.
- Other minor improvements.

## Aquamirae 5 / Big Performance Update
#### General
- **Public GitHub Repository.**
- Mod ID changed from ob_aquamirae to aquamirae.
- Winter Event: In December and January, Cornelia's weapon will be replaced with a festive Sweet Lance, and with a 20% chance can drop from her. This is a unique weapon that can be eaten.

#### Ice Maze
- **Fully fixed lags during biome generation.** The biome is also displayed correctly on world maps.
- The following commands are now available:
<br> /locate biome aquamirae:ice_maze (by biome tag)
<br> /locate structure aquamirae:ship
<br> /locate structure aquamirae:outpost
<br> /locate structure aquamirae:shelter
- Changed the underwater generation, now there is a more diverse flora.
- You will now freeze when falling into water.

#### Mobs
- Spinefish now spawns as a mob and can be caught in a bucket.
- Golden Moths now prefer to spawn in ice arches.
- Anglerfish behavior and model has been improved.

#### Items
- Added Coral Lance ability.
- Added Leggings and Boots of the Three Bolt Armor. A full set will protect you from freezing.
- All lances now have a 25% Attack Range bonus.
- Changed Dead Sea Scroll effects.
- All logbooks added to creative tabs.

#### Gameplay
- Added missing blockstates.
- When you receive an ingredient from a mod, you will immediately unlock all crafting recipes with it.
- Crafts are sorted into groups and categories, like vanilla.
- Added some missing crafts.
- Added new advancements.
- Fixed a bug where three axes were dropped from the vindicator.
- Some other fixes and improvements.

#### Config
- ThreeBoltOverlay config option.
- ChatNotifications config option.