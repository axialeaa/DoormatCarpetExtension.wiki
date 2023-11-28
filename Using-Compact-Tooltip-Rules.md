Interesting to explore, <strong>Doormat</strong> contains 4 settings to compress the visual appearances of certain hefty-looking item tooltips in the game. 
These settings can be enabled client-side (without needing <strong>Doormat</strong> installed on the server).
***

### Enchantments
Enabling [compactEnchantTooltips](https://github.com/axialeaa/DoormatCarpetExtension/wiki/All-Current-Settings#compactEnchantTooltips) compacts all item enchantments to one line by listing them as a cycling carousel. The carousel wraps back around to the top when it gets to the end, and it updates once every second.

If this would be jarring for you, you may feel like leaving it disabled. However, it would have pride of place in a large mining project where you know the enchantments you have on your 60 diamond pickaxes, and don't like the long list that flashes up when you hover over them!
***

### Armor Trims
Setting [compactTrimTooltips](https://github.com/axialeaa/DoormatCarpetExtension/wiki/All-Current-Settings#compactTrimTooltips) to `true` compacts armor trim information to one line by removing the `Upgrade:` text at the top, and conjoining the pattern and material info which usually spans two lines:

```diff
+ Amethyst Coast Armor Trim
- Upgrade:
-  Coast Armor Trim
-  Amethyst Material
```

If you want an even more compact appearance, you can set the rule to `only_pattern`, which retains the material color formatting and removes the material text itself. This is unadvised for the visually-impaired or colorblind:

```diff
+ Coast Armor Trim
- Upgrade:
-  Coast Armor Trim
-  Amethyst Material
```
***

### Smithing Templates
Enabling [compactTemplateTooltips](https://github.com/axialeaa/DoormatCarpetExtension/wiki/All-Current-Settings#compactTemplateTooltips) removes the unnecessary extra lines after the template's type:

```diff
Coast Armor Trim
-
- Applies to:
-  Armor
- Ingredients:
-  Ingots & Crystals
```

All of this information is provided in the smithing table itself, so there's no real drawback to removing it. As always, you can leave this off if it's not for you!
***

### Decorated Pots
Setting [compactPotTooltips](https://github.com/axialeaa/DoormatCarpetExtension/wiki/All-Current-Settings#compactTrimTooltips) to `true` compacts the sherd information by collecting like sherds together and tracking the quantities:

```diff
+ Heart x2
+ Archer
+ Blank
- Heart Pottery Sherd
- Archer Pottery Sherd
- Brick
- Heart Pottery Sherd
```

If you think listing blank sides is too obvious, you can set the rule to `ignore_bricks`. This completely excludes them from the tooltip logic, listing only sherds:

```diff
+ Heart x2
+ Archer
- Heart Pottery Sherd
- Archer Pottery Sherd
- Brick
- Heart Pottery Sherd
```