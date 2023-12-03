These are all the rules currently available in <strong>Doormat</strong>. Like any other [Carpet](https://github.com/gnembon/fabric-carpet) extension and Carpet itself, you can configure these settings via `/carpet`, and list them via `/carpet list`.
***

### accurateAzaleaLeafDistribution
The distribution of azalea leaf types matches the azalea bush the tree is grown from.
These features are controlled through `doormat/worldgen/configured_feature/azalea_tree_many_flowers.json` and `azalea_tree_no_flowers.json` respectively.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### azaleaLeavesGrowFlowers
Azalea leaves grow flowers when fertilized.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### beaconsHealPets
Beacons with their secondary effect set to regeneration can heal nearby tamed mobs.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `SURVIVAL`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### barrelItemDumping
Barrels facing down will eject all of their contained items when opened.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### barrelQuasiConnecting
Whether barrels can be quasi-powered when redstoneOpensBarrels is enabled.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * DON'T GET CONFUSED ABOUT THIS RULE! Interactivity with redstone is not something barrels normally possess. This rule is simply here for inclusion with [redstoneOpensBarrels](#redstoneopensbarrels)!
***

### barrelUpdateType
The type(s) of update barrels emit when changing state, when redstoneOpensBarrels is enabled.
* Type: `NeighbourUpdateMode`
* Default value: `both`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * DON'T GET CONFUSED ABOUT THIS RULE! Interactivity with redstone is not something barrels normally possess. This rule is simply here for inclusion with [redstoneOpensBarrels](#redstoneopensbarrels)!
***

### bellQuasiConnecting
Whether bells can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### bellUpdateType
The type(s) of update bells emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `both`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### bulbOxidationStageSignal
Comparators measure the oxidation stages of copper bulbs, instead of a binary output.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### bulbQuasiConnecting
Whether copper bulbs can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### bulbUpdateType
The type(s) of update copper bulbs emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `both`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### chiseledBookshelfSignalBasis
The thing comparators measure when outputting the signal strength of chiseled bookshelves.
"interaction" is vanilla behavior, and is equal to the last slot interacted with.
"fullness" depends on the number of books in the bookshelf.
Lerped interpolates from 1 to 15, instead of outputting the exact number.
* Type: `ChiseledBookshelfSignalMode`
* Default value: `interaction`
* Allowed options: `interaction`, `fullness`, `fullness_lerped`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### commandBlockQuasiConnecting
Whether command blocks can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### commandRandomTick
Enables /randomtick command to forcibly send randomTicks to the specified block position.
* Type: `String`
* Default value: `true`
* Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`
* Categories: `COMMAND`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * It has an accompanying command
  * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level
  * Currently has an issue with generating multiple features for one plant
***

### compactEnchantTooltips
Compacts the tooltips of enchantments by listing them as a cycling carousel. For more information, [click here](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Using-Compact-Tooltip-Rules)!
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `CLIENT`, `TOOLTIP`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### compactPotTooltips
Compacts the tooltips of decorated pots by grouping like sherds together. For more information, [click here](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Using-Compact-Tooltip-Rules)!
`ignore_bricks` removes bricks from the tooltips entirely.
* Type: `PotTooltipMode`
* Default value: `false`
* Allowed options: `true`, `false`, `ignore_bricks`
* Categories: `CLIENT`, `TOOLTIP`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### compactTemplateTooltips
Compacts the tooltips of smithing templates by removing the "Applies to" and "Ingredients" text. For more information, [click here](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Using-Compact-Tooltip-Rules)!
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `CLIENT`, `TOOLTIP`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### compactTrimTooltips
Compacts the tooltips of armor trims to a single line.
`only_pattern` removes the material text but leaves the color formatting. For more information, [click here](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Using-Compact-Tooltip-Rules)!
* Type: `TrimTooltipMode`
* Default value: `false`
* Allowed options: `true`, `false`, `only_pattern`
* Categories: `CLIENT`, `TOOLTIP`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### comparatorsReadThroughChains
Comparators can read through chains, like in Bedrock Edition.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`PARITY`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#parity), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### comparatorsReadThroughPaths
Comparators can read through dirt paths, like in Bedrock Edition.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`PARITY`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#parity), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### comparatorsReadThroughPistons
Comparators can read through pistons, like in Bedrock Edition.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`PARITY`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#parity), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### composterSideInputs
Items can be inserted into composters from all 6 sides instead of just the top, via hoppers and droppers.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### consistentExplosionImmunity
Explosion-immune blocks also apply this property to their dropped item counterparts.
Though marked as "Works As Intended", this rule technically fixes this bug: https://bugs.mojang.com/browse/MC-212764
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, `EXPERIMENTAL`, `BUGFIX`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Thanks to my friend [intricate](https://github.com/lntricate1) for critiquing my code and providing a formula to calculate explosion immunity on the fly <3
***

### crafterQuasiConnecting
Whether crafters can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### crafterUpdateType
The type(s) of update crafters emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `both`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### cryingObsidianPortalFrames
Crying obsidian can be used in the frames of nether portals.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### deepslateDungeons
Dungeons that generate below y = 0 will be made of cobbled deepslate instead of cobblestone.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `SURVIVAL`, `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * This will not affect previously-generated chunks, so if you intend to feature this modification on a long-term survival world, it's best to enable the setting right away.
***

### disableEndPortalCrossing
Disables travelling through end portals.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `CREATIVE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### disableNetherPortalCrossing
Disables travelling through nether portals.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `CREATIVE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### disablePetAttacking
Disables players harming tamed mobs.
`owned` allows players to hit pets that aren't their own.
* Type: `PetHurtMode`
* Default value: `false`
* Allowed options: `true`, `false`, `owned`
* Categories: `SURVIVAL`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### disableShulkerReproduction
Disables shulkers duplicating when hit by bullets.
Intended to be used in tandem with carpet's shulkerSpawningInEndCities.
* Type: `boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `CREATIVE`, `SURVIVAL`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### dispenserQuasiConnecting
Whether dispensers and droppers can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### dispenserUpdateType
The type(s) of update dispensers and droppers emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `both`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### doorQuasiConnecting
Whether doors can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### doorUpdateType
The type(s) of update doors emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `shape`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Disabling shape updates affects the connection between the two halves of the door
***

### fastLeafDecay
The chance per gametick of leaves decaying when their supporting logs are removed.
0 restores vanilla randomTick behavior, and 0.075 is the same as [Vanilla Tweaks' datapack](https://vanillatweaks.net/picker/datapacks/).
* Type: `Double`
* Default value: `0.0`
* Suggested options: `8.0`, `16.0`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Must be between 0 and 1
***

### fenceGateQuasiConnecting
Whether fence gates can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### fenceGateUpdateType
The type(s) of update fence gates emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `shape`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### fireAspectLighting
Items enchanted with fire aspect can be used to light campfires, candles and TNT, like in Bedrock Edition.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`PARITY`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#parity), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### forceGrassSpread
Grass and mycelium can instantly spread to adjacent fertilized dirt.
This behaves the same as nylium in vanilla.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### growableSwampOakTrees
Oak saplings grow into swamp oaks in swamp biomes.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### hopperQuasiConnecting
Whether hoppers can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### hopperTransferTime
The length of time in ticks it takes for a hopper to transfer an item.
* Type: `Integer`
* Default value: `8`
* Categories: `FEATURE`, [`APRIL_FOOLS`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#april_fools), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Must be a number from 1 to 1200
***

### hopperUpdateType
The type(s) of update hoppers emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `shape`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### huskWashing
Adult husks drop 1-3 sand when converting into zombies.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Technically renewable sand; renamed to avoid conflict with other carpet extension mods
***

### insomniaDaysSinceSlept
The number of sleepless nights after which phantoms can spawn.
* Type: `Integer`
* Default value: `3`
* Suggested options: `3`, `7`
* Categories: `SURVIVAL`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Must be a non-negative number
***

### jukeboxDiscProgressSignal
Comparators measure how much of the music disc has been played by the jukebox, instead of the disc index.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### lampQuasiConnecting
Whether redstone lamps can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### lampUpdateType
The type(s) of update redstone lamps emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `shape`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### leavesNoCollision
Disables the tangibility of leaves, making it easier to traverse areas with lots of trees.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### maxMinecartSpeed
The maximum speed minecarts can travel at in blocks per second.
Underwater max speed will always be half of this number.
* Type: `Double`
* Default value: `8.0`
* Suggested options: `8.0`, `16.0`
* Categories: `CREATIVE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Must be a non-negative number
***

### mossSpreadToCobblestone
Moss can convert nearby cobblestone to mossy cobblestone when fertilized.
This feature is controlled through `doormat/worldgen/configured_feature/mossy_cobblestone_patch.json`.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### mossSpreadToStoneBricks
Moss can convert nearby cobblestone to mossy cobblestone when fertilized.
This feature is controlled through `doormat/worldgen/configured_feature/mossy_stone_bricks_patch.json`.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### noteBlockQuasiConnecting
Whether note blocks can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### noteBlockUpdateType
The type(s) of update note blocks emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `both`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### peacefulMonsterSpawning
Hostile mobs can passively spawn in peaceful mode. For more information, [click here](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Using-peacefulMonsterSpawning)!
* Type: `PeacefulMonstersMode`
* Default value: `false`
* Suggested options: `false`, `true`, `below_surface`, `below_sea`, `unnatural`
* Categories: `SURVIVAL`, `EXPERIMENTAL`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Due to how baked-in the peaceful mob system is, this rule modifies a <strong>LOT</strong> of classes. If I've missed something, report it to me via the Github issues page.
***

### phantomMinSpawnAltitude
The minimum y height the player needs to be standing at in order to spawn phantoms.
* Type: `Integer`
* Default value: `63`
* Suggested options: `63`, `127`, `255`
* Categories: `SURVIVAL`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Must be a non-negative number
***

### pistonMovementTime
The length of time in ticks it takes for a piston to fully extend or retract.
* Type: `Integer`
* Default value: `2`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Must be a number from 1 to 1200
***

### pistonQuasiConnecting
Whether pistons can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### pistonUpdateType
The type(s) of update pistons emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `both`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes: 
  * Expect many issues to arise from removing shape updates from pistons
    * `neither` has the capability of deleting blocks on motion
  * Piston heads currently emit an elusive block update when they start to retract, regardless of this setting
***

### playersDropAllXp
Players drop all of their XP on death instead of a capped amount.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `SURVIVAL`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### portalForceTicking
Nether portal blocks randomTick when lit, like in Bedrock Edition.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`PARITY`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#parity), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### propagulePropagation
Mangrove propagules actually propagate, falling from trees and planting themselves automatically.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### railQuasiConnecting
Whether rails can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### railUpdateType
The type(s) of update rails emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `both`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Disabling either kind of update affects the redstone connections between rails
***

### ravagersStompPlants
Ravagers can break plants, like in Bedrock Edition.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`PARITY`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#parity), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### reachAroundBridging
Blocks can be placed by aiming in front of the block you're standing on, like in Bedrock Edition.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `CLIENT`, [`PARITY`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#parity), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### redstoneOpensBarrels
Powering barrels with redstone forces them open.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * This can be used in tandem with [barrelItemDumping](#barrelItemDumping) to make auto-droppers, and can be customized fully with [barrelQuasiConnecting](#barrelQuasiConnecting) and [barrelUpdateType](#barrelUpdateType).
***

### renewableCobwebs
Cave spider spawners can generate cobwebs each spawn cycle. For more information, [click here](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Using-renewableCobwebs)!
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * This makes me super happy to show you. This feature had a lot of planning and testing put behind it, and it measured my expertise in a really fascinating way. I really hope you enjoy <3
***

### renewableGildedBlackstone
Blackstone adjacent to underwater magma blocks slowly becomes gilded over time.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### renewableSporeBlossoms
Spore blossoms generate underneath fertilized moss blocks.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### retroRepeaterDelay
Repeaters have delays of 2, 4, 10 and 14 ticks respectively, like they did during development of beta 1.3.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: [`RETRO`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#retro), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### softInversion
Redstone torches placed on the sides of pistons deactivate when the piston extends, like in Bedrock Edition.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`PARITY`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#parity), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * This hasn't reached total parity yet. For example, Bedrock Edition's implementation treats pistons as solid blocks in this instance, powering the torch when the piston is powered, not when it extends. Due to the differences in Java Edition's neighbor update system, such an implementation would cause the torches to become budded if the piston was powered and couldn't extend (the thing that gives neighbor updates). I opted for this method, which should stay true to Java's quirks as the real soft inversion does to Bedrock's. :)
***

### solidEntityCollision
Living entities can be collided with like boats.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`APRIL_FOOLS`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#april_fools), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### sporeBlossomDuplication
Spore blossoms drop themselves when fertilized, the same way tall flowers do.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### stickyPillarBlocks
Pillar blocks like logs and bone blocks stick to each other based on the axis direction when moved.
`stick_to_all` causes them to connect to each other regardless of axis direction.
* Type: `ChainStoneMode`
* Default value: `false`
* Allowed options: `true`, `false`, `stick_to_all`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### stickyStickyPistons
Sticky pistons act like directional slime blocks.
`stick_to_all` causes them to stick omnidirectionally like normal slime blocks.
* Type: `ChainStoneMode`
* Default value: `false`
* Allowed options: `true`, `false`, `stick_to_all`
* Categories: `FEATURE`, [`APRIL_FOOLS`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#april_fools), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### structureBlockQuasiConnecting
Whether structure blocks can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### thornyRoseBush
Similarly to sweet berry bushes, rose bushes deal damage when you walk inside them.
This even has a unique death message!
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `SURVIVAL`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### tntQuasiConnecting
Whether TNT can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### tntUpdateType
The type(s) of update TNT emits when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `both`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### torchBurnoutFlickerAmount
The number of times a redstone torch can flicker in the designated timespan before burning out.
* Type: `Integer`
* Default value: `8`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Must be a non-negative number
***

### torchBurnoutTime
The maximum length of time in ticks a torch has to reach its flicker count, before burning out.
40 is the value that matches Bedrock Edition's behavior.
* Type: `Integer`
* Default value: `60`
* Suggested values: `60`, `40`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
* Additional notes:
  * Must be a non-negative number
***

### trapdoorQuasiConnecting
Whether trapdoors can be quasi-powered.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`QC`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### trapdoorUpdateType
The type(s) of update trapdoors emit when changing state.
* Type: `NeighbourUpdateMode`
* Default value: `shape`
* Allowed options: `neither`, `block`, `shape`, `both`
* Categories: `FEATURE`, [`UPDATE`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update), [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### trialSpawnerSheepActivation
Sheep activate trial spawners instead of players.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `CREATIVE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)
***

### zoglinsSpawnInPortals
Zoglins have a chance of spawning inside overworld nether portals.
* Type: `Boolean`
* Default value: `false`
* Allowed options: `true`, `false`
* Categories: `FEATURE`, [`DOORMAT`](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#doormat)