This mod is admittedly rather bloated with [quasiConnectivity](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#qc) and [updateType](https://github.com/axialeaa/DoormatCarpetExtension/wiki/Categories#update) rules, but these are really the things that allow redstone players to get their hands dirty with the concept of configuration. In case you're looking to get your hands dirty but can't seem to pull away from the faucet, let me explain what these rules do and how they work.
***

### Block Updates and Budding
Every time a block is placed, destroyed or replaced, it sends out little messages called "block updates", "neighbour-change updates" or "neighbour updates", to tell the blocks next to it how to react. For example, every time you flick a lever to power a redstone lamp via a redstone wire, you're sending these messages to the redstone dust, and then the redstone dust is sending messages to each next wire in the sequence until it reaches the lamp. The lamp only turns on because the redstone dust told it to, otherwise its own code to determine what "being powered" means just simply never gets run.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/e0ecbef2-f6d9-46a2-a1a8-cd371d68cdfc)
> A lever connected to a lamp via a redstone dust wire.

This is by no exaggeration one-hundredfold more efficient than making the component itself check when it's being powered, because those checks will need to happen every gametick (1/20 of a second). Otherwise, how would it know when the lever is flicked? It could happen at any time.

This method does, however, lead to some interesting quirks which you've probably encountered, either by mistake or on purpose. If, for whatever reason, a block change that was supposed to be reacted to by a neighbouring block just never gave the update, the neighbour is unstable and left to receive a new update before it reacts to this change. In this state, the block update can come from something totally unrelated, like leaves decaying, a block being broken or a note block plonking.

You can get a redstone component in this state by pointing redstone dust into it as shown, and redirecting it to the side with a button. Redstone dust being redirected doesn't give block updates, leaving the lamp in an unstable, "<span title="BUD - Block Update Detector"><u>budded</u></span>" state.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/f0a39c2b-fbed-4e86-b0f6-be8dde7741aa)
> A budded redstone lamp.

The principle behind budding gives rise to some of the most infamous bugs in Minecraft history. TNT duplication, for example, works because the TNT is in a budded state and is then given a neighbour update--usually via a coral fan--after being scheduled to move by the piston.
***

### Shape Updates
Similarly to block updates, certain actions may send messages to other blocks that "listen out" for them like observers, but cannot resolve a budded state. These messages are called "shape updates", "state updates" or rarely "listener updates", and they are mostly used for alerting the game that the block's shape has changed--useful for keeping the two halves of doors together and making connected walls look seamless.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/1bb28f0d-c7ee-424e-b4b0-3f15a8fb1a98)
> The top half of a door flipped open, without having sent shape updates.
***

### Quasi-Connectivity
Now for a history lesson.

Speaking of doors, when Mojang first added droppers, dispensers and pistons into the game, they mistakenly copied and pasted a part of the door code. Copying and pasting is a common coding practice and is usually fairly trivial, but in this case it caused a bug. Doors are two blocks tall and both halves need to react together when powered, so the bottom half needs to be able to check 2 blocks above it for power. As a result, droppers, dispensers and pistons all do the same. By the time Mojang came around to removing it from the game, the community had already become so accustomed to this behaviour that they decided to keep it and make it "intentional". This feature is known as "quasi-connectivity", from "quasi" meaning "resembling".

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/4a2b8247-f49b-4a02-95ab-e3674ff2ac4c)
> A piston receiving quasi-power.

Interestingly, quasi-connectivity is an easy way to get these 3 components into a budded state. Bar a few exceptions, blocks only send block updates to the 6 adjacent blocks around them. A redstone source that is quasi-connected to a component is simply too far away to update the component beneath it.

Like with any budded state, this can be resolved by giving it another block update via a note block for example. Remember that shape updates cannot be used to resolve budded components.

![](https://github.com/axialeaa/DoormatCarpetExtension/assets/116074698/c285bcb3-6205-4f74-af4e-2c8cb2f2e965)
> A noteblock being used to resolve a quasi-powered dropper.

Note (lol) that a note block doesn't need to audibly play a sound in order to give the block update. The thing that causes the update is actually the `powered` blockstate changing, which happens regardless of whether or not the sound is muffled.
***

### Customising the Rules
Quasi-connectivity can be turned on or off for each component, and the default rule functionality always matches vanilla behaviour.

The types of updates given off by components like note blocks when changing state can also be configured, and the rules accept `neither`, `block`, `shape` or `both`. `both` is the vanilla behaviour of note blocks, rails, pistons, TNT, bells and copper bulbs, where all others are `shape`.

Using this information, feel free to mess around with the updateType and quasiConnecting rules, alongside interesting delays that components like lamps have. I've designed them to work in tandem with vanilla Carpet's [quasiConnectivity](https://github.com/gnembon/fabric-carpet/wiki/Current-Available-Settings#quasiconnectivity) setting, allowing you to change the range at which components can be quasi-connected to a power source. I hope you have fun, and please remember to report bugs to me via the [Github issues](https://github.com/axialeaa/DoormatCarpetExtension/issues) page.