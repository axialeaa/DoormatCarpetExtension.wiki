As mentioned in the page [On Quasi-Connectivity and Block Updates][oqcabu-page], the **Tinker Kit** is the most fleshed-out feature in **Doormat** so far. I'm very passionate about making it as accessible for people to use as possible, and I hope that this page will help to make that ever more clear. I'll dive into some of the technical aspects, with the hope that I can continue to receive feedback and support!
***

### What the hell is a "blinker pit"?
Simply put, the **Tinker Kit** is the name I have given to the series of customization options present in **Doormat**'s feature set which allow players to tweak--tinker--with specific properties of certain redstone components. The 4 supported properties are:

- Quasi-connectivity (whether the component supports it, and from what range it can detect a power source).
- The types of updates blocks emit when changing state, e.g. neighbor updates but not shape updates.
- The innate activation/deactivation delay of the component.
- The tick priority of the scheduled tick emitted by a component (only applicable to components with non-zero-tick delays).

These are modifiable via their respective commands: `/quasiconnectivity`, `/updatetype`, `/delay` and `/tickpriority`.

[oqcabu-page]: https://github.com/axialeaa/DoormatCarpetExtension/wiki/On-Quasi%E2%80%90Connectivity-and-Block-Updates