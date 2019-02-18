**Configurations**

| Mod | Config | Default | Unit |
| --- | ------ | ------- | ---- | 
| Cellar | GrowthcraftCellarConfig.fermentTime | 24000 | ticks |
| Rice| GrowthcraftRiceConfig.fermentTime | 24000 | ticks | 
| Rice | GrowthcraftRiceConfig.brewTime | 1 | minutes |

**Brew Kettle**

| Device | Input | Additive | Duration | Output |
| ------ | ----- | -------- | ----- | ------ |
| Brew Kettle | Water (1000mb) | Thistle (1) |  60 secs | Rennet (1000mb) |
| Brew Kettle | Water (1000mb) | Stomach (1) |  60 secs | Rennet (1000mb) |
| Brew Kettle | Skim Milk (250mb) | Sugar (1) | 60 secs | Pasteurized Milk (250mb) |
| Brew Kettle (Lid) | Water (250mb) | Rice (1) | brewTime | Rice Water (200mb) |
| Brew Kettle | Rice Water (250mb) | Brown Mushroom (1) | 1 minute | Sake Mash (250mb) |
| Brew Kettle | Rice Water (250mb) | Red Mushroom (1) | 1 minute | Sake Mash (250mb) |

**Fermentation Barrel**

| Input | Additive | Duration | Output |
| ----- | -------- | ----- | ------ |
| Young Mead (1b) |  Brewer's Yeast (1) | fermentTime | Mead Fermented (1b) |
| Young Mead (1b) |  Nether Wart (1) | fermentTime * 0.66 | Mead Fermented (1b) |
| Sake Mash (1b) | Nether Wart (1) | fermentTime * 0.66 | Sake Fermented (1b) |
| Sake Fermented (1b) | Glowstone Dust (1) | fermentTime  | Sake Potent (1b) |
| Sake Potent (1b) |  Glowstone Dust (1) | fermentTime  | Sake Potent (1b) |
| Sake Fermented (1b) | Redstone (1) | fermentTime | Sake Extended (1b) |
| Sake Extended (1b) | Redstone (1) | fermentTime | Sake Hyper-Extended (1b) |
| Sake Potent (1b) |  Redstone (1) | fermentTime  | Sake Potent Extended (1b) |
| Sake Potent Extended (1b) |  Redstone (1) | fermentTime  | Sake Potent Hyper-Extended (1b) |



