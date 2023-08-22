![](https://github.com/GrowthcraftCE/Growthcraft-1.12/blob/master/src/main/resources/grc_apples_logo.png)

Growthcraft Apples is a mod which changes how apples are farmed in-game. In addition to this, it also adds Apple Ciders as a new product from apples.

## Farming

The first step in growing apples is by obtaining an apple sapling. An apple sapling can be crafted from an apple. Placing an apple in either a crafting table or the player crafting grid will produce an apple sapling. 

Place the apple sapling on ground, like you would an oak sapling, and after some time, the sapling will grow into an apple tree. The tree looks exactly like a normal oak tree, but will never be a large-branched oak tree. The only difference between the two trees is that the leaves of the apple tree is special. Every leaf block of an apple tree has a chance to spawn an apple block below it, provided that the space below the leaf is air or empty (just like a pumpkin or watermelon stem).

The apple blocks will then grow into maturity for three visible stages. The first stage is a small green apple. The apple is bigger and is colored orange-green at the second stage. During the last stage, the apple is much bigger and is fully colored red.

Destroying the apple at its first and second stage will yield nothing, therefore wasting the apple. It will drop one apple when destroyed at it's last stage. Once the apple is destroyed (either by harvesting or literally get destroyed), the apple leaf above it is now free again to spawn another apple. 

Only naturally generated apple leaves (through apple saplings) can bear apples. Sheared apple leaves act the same as a sheared oak leaves.

Bonemeal can be applied to the apple to instantly advance it to its final stage.

## Booze
### Apple Cider

| ID  | Name          | Tipsy           | Effects                                                    | Food Stats      | Tags                   | Preparation Method                                                                      |
| --- | ------------- | --------------- | ---------------------------------------------------------- | --------------- | ---------------------- | --------------------------------------------------------------------------------------- |
| 0   | Apple Juice   | n/a             | `n/a`                                                      | ![][hungerbar]  | Young                  | ![][apple] > ![][mech-press]                                                            |
| 1   | Apple Cider   | (0:45) @ 4.5%   | `Absorption I` (1:30)                                      | ![][hungerbar]  | Fermented              | Ferment `Young` Apple Cider WITH ![][brewers-yeast] OR ![][nether-wart]                 |
| 2   | Apple Cider   | (0:45) @ 8.0%   | `Absorption II` (:45)                                      | ![][hungerbar]  | Fermented, Potent      | Ferment `Fermented` Apple Cider WITH ![][glowstone-dust]                                |
| 3   | Apple Cider   | (0:45) @ 4.5%   | `Absorption I` (4:00)                                      | ![][hungerbar]  | Fermented, Extended    | Ferment `Fermented` Apple Cider WITH ![][redstone-dust]                                 |
| 4   | Silken Nectar | (0:45) @ 4.5%   | `<Random Positive Buff>` I (10:00)                         | ![][hungerbar]  | Fermented, Magical     | Ferment `Fermented` Apple Cider WITH ![][ethereal-yeast]                                |
| 5   | Apple Cider   | (0:45) @ 11.25% | `(80%) Absorption III` (1:30) OR `(20%) Wither III` (1:30) | ![][hungerbar]  | Fermented, Intoxicated | Ferment `Fermented, Potent` OR `Fermented, Extended` Apple Cider WITH ![][origin-yeast] |
| 6   | Apple Cider   | (0:45) @ 4.5%   | `Poison I` (1:30)                                          | ![][hungerbar]  | Fermented, Poisoned    | Ferment ANY Apple Cider WITH Netherrash                                                 |

[apple]: images/itempanel_icons_32/apple.png "Apple"
[brewers-yeast]: images/itempanel_icons_32/brewers_yeast.png "Brewers Yeast"
[ethereal-yeast]: images/itempanel_icons_32/ethereal_yeast.png "Ethereal Yeast"
[glowstone-dust]: images/itempanel_icons_32/glowstone_dust.png "Glowstone Dust"
[hungerbar]: images/Hungerbar.png "Hungerbar"
[mech-press]: images/itempanel_icons_32/mechanical_press.png "Mechanical Press"
[nether-wart]: images/itempanel_icons_32/nether_wart.png "Nether Wart"
[origin-yeast]: images/itempanel_icons_32/origin_yeast.png "Origin Yeast"
[redstone-dust]: images/itempanel_icons_32/redstone.png "Redstone"

## Version History
### Growthcraft 4 
* Mature apples no longer automatically drop into the world. 
* Removed Apple Cores as a source for making Apple Sapling.
