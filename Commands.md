These are all custom commands currently available in **Doormat**. They can all be configured using their counterpart rules under `/carpet`, but are usually enabled by default.
***

### /quasiconnectivity

* `/quasiconnectivity list` - Finds and displays all quasi-connectivity values.
* `/quasiconnectivity get <component>` - Finds and displays the `component`'s quasi-connectivity value.
* `/quasiconnectivity set <value> all` - Sets all quasi-connectivity values to `value`.
* `/quasiconnectivity set <value> <component>` - Sets the `component`'s quasi-connectivity value to `value`.
* `/quasiconnectivity reset all` - Resets all quasi-connectivity values to default.
* `/quasiconnectivity reset <component>` - Resets the `component`'s quasi-connectivity value to default.
* `/quasiconnectivity file load` - Loads all quasi-connectivity and update type values from the config file. (debug mode only)
* `/quasiconnectivity file update` - Updates the config file with any new quasi-connectivity or update type value modifications. (debug mode only)

This command is enabled via commandQC, and gives you the ability to tweak the range at which certain redstone components can receive quasi-power. By default, `minecraft:dispenser`, `minecraft:dropper`, `minecraft:piston` and `minecraft:sticky_piston` are set to 1, where all others are 0. `value` accepts any non-negative integer (the suggested inputs for `value` will always be 0 and whatever [quasiConnectivity] is set to), while `component` accepts any block identifier. With **Doormat**, this is the only place where [quasiConnectivity] is used; all previous functionality is overwritten by this command.
***

### /randomtick

* `/randomtick`
* `/randomtick <x> <y> <z>`
* `/randomtick <x> <y> <z> <count>`

Enabled via commandRandomTick, this command allows you to forcibly send the specified number of randomTicks to the specified block position. The number must be below 4096, and the block at the position must support randomTicking for this command to succeed.
***

### /updatetype

* `/updatetype list` - Finds and displays all update type values.
* `/updatetype get <component>` - Finds and displays the `component`'s update type value.
* `/updatetype set <value> all` - Sets all quasi-connectivity values to `value`.
* `/updatetype set <value> <component>` - Sets the `component`'s update type value to `value`.
* `/updatetype reset all` - Resets all quasi-connectivity values to default.
* `/updatetype reset <component>` - Resets the `component`'s update type value to default.
* `/updatetype file load` - Loads all quasi-connectivity and update type values from the config file. (debug mode only)
* `/updatetype file update` - Updates the config file with any new quasi-connectivity or update type value modifications. (debug mode only)

Similarly to /quasiconnectivity, this command allows you to modify the behaviors of certain redstone components. Differently though, is that this controls the types of updates these components emit when changing state. `value` accepts `neither`, `shape`, `block` or `both`, while `component` accepts any block identifier.

[quasiConnectivity]: https://github.com/gnembon/fabric-carpet/wiki/Current-Available-Settings#quasiconnectivity