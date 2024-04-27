**Doormat**'s so-called Tinker Kit is the largest feature I've ever had the pleasure of writing, and it really is the thing that allows redstone players to get their hands dirty with the concept of configuration. In case you're also looking to get your hands dirty but can't seem to pull away from the faucet, let me explain what it does and how it works.
***

### Block Updates and Budding
Every time a block is placed, destroyed or replaced, it sends out messages called "block updates", "neighbor-change updates" or "neighbor updates", to tell the blocks next to it how to react. For example, flicking a lever to power a redstone lamp via a redstone wire sends updates to the redstone dust, which sends updates to each next wire in the sequence until it reaches the lamp. The lamp only turns on because the redstone dust told it to.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/e0ecbef2-f6d9-46a2-a1a8-cd371d68cdfc)
> A lever connected to a lamp via a redstone dust wire.

This method is significantly more efficient than making the component itself check when it's being powered, because those checks will need to happen every game tick (1/20 of a second). Otherwise, how would it know when the lever is flicked? It could happen at any time. However, the system does lead to some rather interesting quirks. If a block’s change-of-state was supposed to be reacted to by a neighboring block but failed to give the update, the neighboring block is unstable and won’t react to the change until it’s given a new update. In this state, the block update can come from something totally unrelated: leaves decaying, a block breaking or a note block playing.

You can get a redstone component in this state by pointing redstone dust into it as shown, and redirecting it to the side with a button. Redstone dust being redirected doesn't give block updates, leaving the lamp in an unstable, "<abbr title="BUD: Block Update Detector">budded</abbr>" state.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/f0a39c2b-fbed-4e86-b0f6-be8dde7741aa)
> A budded redstone lamp.

The principle behind budding gives rise to some of the most infamous bugs in Minecraft history. For example, TNT duplication works because the TNT is in a budded state and then given a neighbor update--usually via a coral fan--after being scheduled to move by the piston.
***

### Shape Updates
Similarly to block updates, certain actions may send messages to other blocks that "listen out" for them like observers, but cannot resolve a budded state. These messages are called "shape updates", "state updates" or rarely "listener updates", and they are mostly used for alerting the game that the block's shape has changed--useful for keeping the two halves of doors together and making connected walls look seamless.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/1bb28f0d-c7ee-424e-b4b0-3f15a8fb1a98)
> The top half of a door flipped open, without having sent shape updates.
***

### Quasi-Connectivity
When Mojang first added droppers, dispensers and pistons into the game, they mistakenly copied and pasted a part of the door code. Doors are two blocks tall and both halves need to react together when powered, so the bottom half needs to be able to check 2 blocks above it for power. As a result, droppers, dispensers and pistons all do the same. By the time Mojang came around to removing it from the game, the community had already become so accustomed to this behavior that they decided to keep it and make it a feature. This is known as "quasi-connectivity", from "quasi" meaning "resembling".

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/4a2b8247-f49b-4a02-95ab-e3674ff2ac4c)
> A piston receiving quasi-power.

Interestingly, quasi-connectivity is an easy way to get droppers, dispensers and pistons into a budded state. Bar a few exceptions, block changes only send block updates to the 6 adjacent blocks around them. A redstone source that is quasi-connected to a component is simply too far away to update the component beneath it.

Like with any budded state, this can be resolved by giving it another block update via a note block for example. Remember that shape updates cannot be used to resolve budded components.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/c285bcb3-6205-4f74-af4e-2c8cb2f2e965)
> A note block being used to resolve a quasi-powered dropper.

Consider that a note block doesn't need to audibly play a sound in order to give the block update. The thing that causes the update is actually the `powered` state changing, which happens regardless of whether the sound is muffled.
***

### The Tinker Kit
The Tinker Kit is the name given to the dynamic duo of **Doormat**'s commands that give you the ability to configure the behaviors of redstone components: /quasiconnectivity and /updatetype.

The range at which quasi-connectivity works for each component can be tweaked using the [/quasiconnectivity](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Commands#/quasiconnectivity) command, enabled via commandQC. Setting a value to 1 is equivalent to "toggling it on" in the vanilla sense, but higher values can be entered for.. well.. insanity. Especially when pairing it with [/updatetype](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Commands#/updatetype) command which modifies the types of updates redstone components emit when changing states. Remember to report bugs to me via the [Github issues page](https://github.com/axialeaa/DoormatCarpetExtension/issues).