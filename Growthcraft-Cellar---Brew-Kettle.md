## Grain
Wheat in the stone cutter makes grain

## Roasting Grain
Using the roaster, roast the grain to the desired darkness. Adding redstone dust will determine how long the roaster will run to process the given grain. No redstone will actually be consumed.

| Roasted Grain | Redstone | Ticks | Secs |
| ------------- | -------- | ----- | ---- |
| Pale Golden Roasted Grain | 1 | 400 | 20 |
| Golden Roasted Grain | 2 | 600 | 30 |
| Amber Roasted Grain | 3 | 800 | 40 |
| Deep Amber Roasted Grain | 4 | 1000 | 50 |
| Copper Roasted Grain | 5 | 1200 | 60 |
| Deep Copper Roasted Grain | 6 | 1400 | 70 |
| Brown Roasted Grain | 7 | 1600 | 80 |
| Dark Roasted Grain | 8 | 1800 | 90 |

## Wort
Add the roasted grain to water in the brew kettle to produce the given "Wort". 

Add hops to the given Wort to produce Hopped Wort. Note not all ales will have a hops requirement (stouts). 

Adding roasted grain to a "Roasted Grain" Wort will make the basis of an Imperial style ale which will add a secondary effect after fermentation.

| Fluid | Amount | Input Item | Ticks | Secs | Result |
| ----- | ------ | ---------- | ----- | ---- | ------ |
| Water | 250 mb | "Roasted" Grain | 600 | 30 | Roasted Grain Wort 250 mb |
| "Roasted" Wort | 250 mb | "Roasted" Grain | 600 | 30 | Roasted Grain Wort (Imperial) 250 mb |

## Fermenting
Add the wort to a fermentation barrel with yeast to produced the given fermented ale and start using the effects.  

Add redstone to the fermentation barrel to increase duration.  

Add glowstone to the fermentation barrel to increase effect level.  

| Fluid | Amount | Input Item | Ticks | Secs | Result |
| ----- | ------ | ---------- | ----- | ---- | ------ |
| "Roasted" Grain Wort | 1000 mb | Yeast Variety | 3600 | 180 | Fermented Style "Ale" |
| Fermented Fluid | 1000 mb | Redstone | See Below | See Below | Duration Level +1 |
| Fermented Fluid | 1000 mb | Glowstone | ? | ? | Effect Level +1 |

| Duration Level | Length | Ferment Ticks | Secs |
| -------------- | ------ | ------------- | ---- |
| 1 (Default) | 0:30 | - | - |
| 2 | 3:00 | 3600 | 180 |
| 3 | 8:00 | 9600 | 480 |


| Wort | Yeast | Result | Effect |
| ---- | ----- | ------ | ------ |
| Pale Golden Wort | Brewers Yeast | Pale Ale | Haste I (0:30) |
| Pale Golden Wort | Lager Yeast | Pale Lager | Speed I (0:30) |
| Golden Wort | Brewers Yeast | India Pale Ale | Regeneration I (0:30) |
| Golden Wort | Lager Yeast | Pilsner | Resistance I (0:30) |
| Amber Wort | Brewers Yeast | Amber Ale | Haste II (3:00) |
| Amber Wort | Lager Yeast | Amber Lager | Speed II (3:00) |
| Deep Amber Wort | Lager Yeast | Vienna Lager | Luck (1:00) |
| Copper Wort | Brewers Yeast | Copper Ale | Regeneration II (3:00) |
| Copper Wort | Lager Yeast | Copper Lager | Resistance II (3:00) |
| Deep Copper Wort | Brewers Yeast | Old Port Ale | Luck (5:00) |
| Brown Wort | Brewers Yeast | Brown Ale | Haste III (5:00) |
| Brown Wort | Lager Yeast | Brown Lager | Speed III (5:00) |
| Dark Wort | Brewers Yeast | Stout | Regeneration III (5:00) |
| Dark Wort | Lager Yeast | Black Lager | Resistance III  (5:00) |
| Stout | Brewers Yeast | Imperial Stout | Hero of the Village (5:00) |


