#Existing Resources
All list resources existing in Vanilla will be available to both JSON and CraftTweaker scripts. Casing doesn't matter.

JSON:
```JSON
"soundType":"wood",
"blockMaterial":"wood",
"creativeTab":"misc"
```

CraftTweaker:
```
import mods.tailoredobjects.Resources;
Resources.getBlockMaterial("wood");
Resources.getSoundType("wood");
Resources.getCreativeTab("misc");
```

## Block Materials (Only those added by Vanilla, feel free to request others)
Air, Grass, Ground, Wood, Rock, Iron, Anvil, Water, Lava, Leaves, Plants, Vine, Sponge, Cloth, Fire, sand, Circuits, Carpet, Glass, Redstone_Light, TNT, Coral, Ice, Packed_Ice, Crafted_Snow, Cactus, Clay, Gourd, Dragon_Egg, Portal, Cake, Web

## Sound Types (Only those added by Vanilla, feel free to request others)
Wood, Ground, Plant, Stone, Metal, Glass, Cloth, Sand, Snow, Ladder, Anvil, Slime

## Creative Tabs (Includes all mod tabs too, in most cases)
Building_Blocks, Decorations, Redstone, Transportation, Misc, Food, Tools, Combat, Brewing, Materials