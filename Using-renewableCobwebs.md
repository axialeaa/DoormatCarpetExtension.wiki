[renewableCobwebs](https://github.com/axialeaa/DoormatCarpetExtension/wiki/All-Current-Settings#renewableCobwebs) is one of the more complex and fleshed-out features in <strong>Doormat</strong>, and the mechanics behind it are rather convoluted. For good reason, I might add--this implementation feels rather pure and faithful to Minecraft's own goals. I've dedicated this page to diving into these mechanics without fear of making the [settings page](https://github.com/axialeaa/DoormatCarpetExtension/wiki/All-Current-Settings) too long!
***

### Spawn Cycles and Spawn Ranges
The most essential element of farming cobwebs is the monster spawner from where they originated. When a player is within 16 blocks of the spawner, they will attempt to spawn up to 4 mobs of their contained type every 10 to 40 seconds. Crucially, spawners will fail all spawn attempts when there are too many mobs within the spawn range.

Cobwebs may generate inside this spawn range each spawn cycle when the mob inside the cage (and therefore being spawned) is a cave spider.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/b5e245d5-7faf-4ce4-adc2-03d3abac1a19)
> All possible cobweb generation spots around a spawner.
***

### Supporting Faces
When cobwebs attempt to generate, Doormat's code will first check in all 6 directions of the block position for "supporting faces". This just means a full, squared-meter block face adjacent to the block position, as exemplified in the image below.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/17d48030-8630-4e93-a8c7-9f146de032a8)
> An example of a valid spot for cobweb generation.

If the code finds at least 2 supporting faces, it will pick a random number between 0 exclusive and the number of supporting faces + 128 inclusive. If this number is larger than 128, the cobweb will be placed.
***

### Trial Spawners
Starting from 1.20.3, Doormat also supports the new trial spawners in the renewableCobwebs rule. Due to the nature of trial spawners' environments, I deemed it inappropriate to copy the range check from monster spawners which would quickly clutter the room with cobwebs, impeding the trial chamber fight. Instead, they will generate in a 3x3 "ring". The supporting face logic is the same, but the chance of a cobweb generating is higher to accommodate the decrease in possible spawning locations.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/8e4db1e4-8a9e-4c4c-8dc8-d25ccd5bbb97)
> All possible cobweb generation spots around a trial spawner.