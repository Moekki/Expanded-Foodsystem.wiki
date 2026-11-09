# Farming

Expanded Foodsystem adds seven field crops, five bushes and vines, a handful of herbs and spices, and Salt Ore. Where to find the first seeds is listed on [Ingredient Sources](Ingredient-Sources).

## Field crops

| Crop | Planted from | Notes |
|---|---|---|
| <img src="images/items/pepper.png" width="24"> Bell Pepper | Bell Pepper Seeds | |
| <img src="images/items/lettuce.png" width="24"> Lettuce | Lettuce Seeds | Seeds only come from villages and farmers |
| <img src="images/items/onion.png" width="24"> Onion | Onion Seeds | |
| <img src="images/items/tomato.png" width="24"> Tomato | Tomato Seeds | |
| <img src="images/items/cucumber.png" width="24"> Cucumber | Cucumber Seeds | |
| <img src="images/items/corn.png" width="24"> Corn | Corn Seeds | Grows two blocks tall |
| <img src="images/items/rice.png" width="24"> Rice | Rice Seeds | Grows in water, see below |

Plant them on farmland like wheat. They grow with light and random ticks, and bone meal works on all of them. A ripe crop drops its harvest and some seeds back; a young one only gives the seed you planted.

Corn grows a second block on top once it is half grown. Breaking either half harvests the whole plant.

## Rice paddies

Rice doesn't grow on farmland. It needs a paddy:

1. Dig a hole one block deep in dirt, grass, mud or farmland and fill it with a water source. The water must be exactly one block deep with air above it.
2. Aim at the ground under the water and plant the rice seeds.
3. The plant keeps the water in its block and grows two blocks tall. It needs light, nothing else.

A ripe plant drops 2 to 4 rice and some extra seeds. Breaking it leaves the water where it was, so you can replant right away. A long trench of water with a path between two rows works well as a rice field.

> Rice planted on farmland in older versions stops growing. Harvest it and replant it in water.

## Bushes and vines

| Plant | Planted from | Harvest |
|---|---|---|
| <img src="images/items/strawberries.png" width="24"> Strawberry Bush | Strawberry Seeds | 2–4 Strawberries |
| <img src="images/items/tea_leaves.png" width="24"> Tea Bush | Tea Seeds | 2–3 Tea Leaves |
| <img src="images/items/coffee_beans.png" width="24"> Coffee Bush | Coffee Beans | 2–4 Coffee Beans |
| <img src="images/items/grapes.png" width="24"> Grape Vine | Grape Seeds | 2–4 Grapes |
| <img src="images/items/hops.png" width="24"> Hop Vine | Hop Seeds | 2–3 Hops |

Plant them on dirt or grass. They grow through four stages; once fully grown, right-click to pick the harvest. The plant stays and grows back, so a few bushes are enough for a steady supply. Bone meal speeds them up. Breaking a bush gives you its seed back.

What to do with the harvest:

- **Tea leaves:** dry them on the [Drying Rack](Drying-Rack) for green tea, or ferment them in the [Fermentation Barrel](Fermentation-Barrel) for black tea.
- **Coffee beans:** roast them in the [Frying Pan](Frying-Pan), grind them in the [Mortar](Mortar), then brew coffee in the [Cooking Pot](Cooking-Pot).
- **Grapes and hops:** wine and beer in the [Fermentation Barrel](Fermentation-Barrel).
- **Strawberries:** smoothies, shakes, ice cream and cake.

## Herbs and spices

| Item | Wild source | Grows in the herb planter |
|---|---|---|
| <img src="images/items/herbs.png" width="24"> Herbs | grass | yes |
| <img src="images/items/mint.png" width="24"> Mint | grass | yes |
| <img src="images/items/garlic.png" width="24"> Garlic | village chests | yes |
| <img src="images/items/basil.png" width="24"> Basil | grass, village chests | yes |
| <img src="images/items/thyme.png" width="24"> Thyme | grass, village chests | yes |
| <img src="images/items/rosemary.png" width="24"> Rosemary | grass, village chests | yes |
| <img src="images/items/ginger.png" width="24"> Ginger | grass, village chests | yes |
| <img src="images/items/turmeric.png" width="24"> Turmeric | grass, village chests | yes |
| <img src="images/items/chili.png" width="24"> Chili | farmer (level 4) | yes |
| <img src="images/items/cinnamon.png" width="24"> Cinnamon | farmer (level 4) | no |

Farmers sell all of them at some level, see [Ingredient Sources](Ingredient-Sources#farmer-trades). Herbs are not planted in the ground. Put the first one you find into a [Herb Planter](Herb-Planter) and it keeps producing copies. Cinnamon is the only spice that you always buy from farmers.

## Salt

Salt Ore generates in the Overworld between Y -32 and Y 96, in stone and deepslate, in small veins. Mining it drops **Raw Salt**; smelt that in a furnace to get **Salt**. Salt is used in a lot of recipes, so it's worth keeping a stack around. Village chests and journeyman (level 3) farmers are good backup sources.

You can also farm it with a **Salt Pan**, crafted from five bricks in a U shape:

<img src="images/salt_pan.png" width="640" alt="Salt pans from empty to a full salt crust">

Pour in a water bucket, or put the pan next to a water source and it fills itself. A row of pans along a shore keeps refilling on its own. Under open sky the water evaporates during the day; it stops at night, in the rain and under a roof. Once the white crust is there, right-click for 2 Raw Salt and smelt it like the ore drop. If you break a pan with a finished crust you still get the salt. `salt_pan_evaporation_chance` in the [Configuration](Configuration) changes the speed.

## With Season System

When [Season System](Integrations#season-system) is installed, it decides in which seasons these crops grow and how fast. Without it, all crops grow all year like vanilla crops.
