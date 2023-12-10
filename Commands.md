These are all custom commands currently available in <strong>Doormat</strong>. They can all be configured using their counterpart rules under `/carpet`, but are usually enabled by default if I deem their functionality to not be too overboard!
***

### /quasiconnectivity

* `/quasiconnectivity <reset>`
* `/quasiconnectivity <component>`
* `/quasiconnectivity <component> <true|false>`

This command is enabled via commandQC, and gives you the ability to toggle whether certain redstone components should be capable of receiving quasi-power. By default, `dispenser` and `piston` are true, where all others are false. Note: `dispenser` refers to dispensers and droppers, `piston` refers to both pistons and sticky pistons, and `door`, `trapdoor` and `fence_gate` refer to every respective type including most modded-in variants.

`reset` restores all default values.
***

### /randomtick

* `/randomtick <x> <y> <z>`
* `/randomtick <x> <y> <z> <count>`

Enabled via commandRandomTick, this command allows you to forcibly send the specified number of randomTicks to the specified block position. The number must be below 4096, and the block at the position must support randomTicking for this command to succeed.
***

### /updatetype

* `/updatetype <reset>`
* `/updatetype <component>`
* `/updatetype <component> <neither|block|shape|both>`

Similarly to /quasiconnectivity, this command allows you to modify the behaviors of certain redstone components. Differently though, is that this controls the types of updates these components emit when changing state.

`reset` restores all default values.