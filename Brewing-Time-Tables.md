**Configurations**

| Mod | Config | Default | Unit |
| --- | ------ | ------- | ---- | 
| Cellar | GrowthcraftCellarConfigfermentTime | 24000 | ticks |
| Rice| GrowthcraftRiceConfig.fermentTime | 24000 | ticks | 
| Rice | GrowthcraftRiceConfig.brewTime | 1 | minutes |

**Brew Kettle**

| Device | Input | Additive | Duration | Output |
| ------ | ----- | -------- | ----- | ------ |
| Brew Kettle | Water (1000mb) | Thistle (1) |  60 secs | Rennet (1000mb) |
| Brew Kettle | Skim Milk (250mb) | Sugar (1) | 60 secs | Pasteurized Milk (250mb) |
| Brew Kettle (Lid) | Water (250mb) | Rice (1) | brewTime | Rice Water (200mb) |

**Fermentation Barrel**

| Input | Additive | Duration | Output |
| ----- | -------- | ----- | ------ |
| Young Mead (1000mb) |  Brewer's Yeast (1) | fermentTime | Mead Fermented (1000mb) |
| Young Mead (1000mb) |  Nether Wart (1) | fermentTime * 0.66 | Mead Fermented (1000mb) |
| Rice Water (250mb) | Brown Mushroom (1) | 1 minute | Sake Mash (250mb) |
| Rice Water (250mb) | Red Mushroom (1) | 1 minute | Sake Mash (250mb) |

