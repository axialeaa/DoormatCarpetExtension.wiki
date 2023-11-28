Though simple in principle, [peacefulMonsterSpawning](https://github.com/axialeaa/DoormatCarpetExtension/wiki/All-Current-Settings#peacefulMonsterSpawning) is, by far, the most complicated rule I've added to <strong>Doormat</strong> so far. It modifies a total of 18 classes, just to bypass instances of `getDifficulty() != Difficulty.PEACEFUL` all throughout the game! For this reason, I've dedicated this page to breaking up the functionality of each enumerator option so you can streamline your peaceful playthrough!
***

### Enum Options
After typing in `/carpet peacefulMonsterSpawning`, you can append any of the 5 enum options: `false`, `true`, `below_surface`, `below_sea` or `unnatural`. False retains vanilla behavior, whereas true extends easy mode behavior to peaceful as well.
***

### Below_Surface and Heightmaps
Heightmaps are in-game methods to store the highest block on an x and z coordinate, based on certain parameters:
* `WORLD_SURFACE` looks for the highest non-air block.
* `OCEAN_FLOOR` is the same as world surface but ignores blocks without a collision box, consequently ignoring liquids.
* `MOTION_BLOCKING` is the same as ocean floor but includes liquids.
* `MOTION_BLOCKING_NO_LEAVES` is the same as motion blocking but ignores leaves.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/3c52fa8d-4abd-43b0-a18e-be357ba38317)
> An example terrain column, with the corresponding heightmap values labelled.

Choosing `below_surface` makes sure all monsters spawn beneath the `MOTION_BLOCKING_NO_LEAVES` heightmap type, restricting them to rooms with rooves, caves, beneath overhangs and inside archways.

Due to the no leaves specification, they will not spawn in forests.
***

### Below_Sea and the Sea Level
In vanilla Minecraft, the sea level is at y = 63. Choosing `below_sea` makes sure all monsters spawn beneath this y value, restricting them to primarily totally underground areas, with the exception of drowned zombies and anything spawned via structures, spawners or player instigation.
***

### Unnatural and Spawn Types
Spawn types are in-game fields to control the ways in which mobs may spawn into the world, distinguishing spawn eggs from breeding, for example:
* `NATURAL` is the most common spawn type, and is the type used by raiders, phantoms, cats in villages and anything that spawns from the r128 sphere around the player.
* `CHUNK_GENERATION` is for mobs that generate as part of the world itself, so that it doesn't feel underpopulated when you start up.
* `SPAWNER` is for mobs that spawn from monster spawners.
* `STRUCTURE` is for mobs that spawn inside structure bounding boxes. It is also the type used by pillager patrols and zombified piglins that spawn inside nether portals.
* `BREEDING` is, self-explanatorily, the type used by mobs that spawn from two parent mobs breeding.
* `MOB_SUMMONED` is for mobs that are spawned from other mobs. This currently only applies to vexes spawned via evokers, and iron golems spawned via villagers.
* `JOCKEY` is the type used by mobs that are automatically riding other mobs, affecting zombies riding chickens and striders riding other striders.
* `EVENT` is the type used by unique in-game spawning conditions, affecting raids, zombie sieges and wandering traders.
* `CONVERSION` is for mobs that are spawned via another mob "turning into" them, which from a code perspective is just that mob being removed and a different mob being summoned in its place.
* `REINFORCEMENT` is for zombies that spawn via other zombies getting damaged by the player.
* `TRIGGERED` is for mobs that spawn from being provoked to do so by the player. This affects skeleton horses from skeleton horse traps, as well as wardens from sculk shriekers.
* `BUCKET` is the type used by aquatic mobs that enter the world from being dropped from a bucket.
* `SPAWN_EGG` is for mobs that spawn from spawn eggs. Again, pretty self-explanatory, but this does happen to affect armour stands too.
* `COMMAND` is for mobs that are spawned via the `/summon` command.
* `DISPENSER` is the type used by mobs that spawn from dispensers, either via spawn eggs or aquatic mob buckets.
* `PATROL` is exclusively used for pillager patrols.
* `TRIAL_SPAWNER` is the type used by mobs that spawn from trial spawners.

Choosing `unnatural` makes sure all monsters that spawn do so from spawn types excluding `NATURAL` and `CHUNK_GENERATION`. This still allows you to beat the game, since the only bottleneck for doing so in vanilla peaceful mode is the gathering of blaze rods.