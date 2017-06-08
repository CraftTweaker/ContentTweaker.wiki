# Fields 
(Note: Required Fields will never have a default value, empty defaults means null)

|Name|Type|Required|Default Value|Notes|
|---|---|---|---|---|
|unlocalizedName|String|Yes||Name, should be all lowercase|
|maxStackSize|int|No|64|Maximum number of Items allowed in a Stack|
|rarity|EnumRarity|No|COMMON|How rare an item is, determines ToolTip color|
|creativeTabs|CreativeTabs|No|Misc|See [[Resources|Resources]] for info|
|toolClass|String|No||What blocks can break|
|toolLevel|int|No|-1|The level of blocks can be broken|
|beaconPayment|boolean|No|false|Can this be given to a beacon to enable bonuses|
|itemRightClick|IItemRightClick|No||Called when Player right clicks with this Item. See [[Functions|Functions]] for more info|

```
import mods.contenttweaker.VanillaFactory;
import mods.contenttweaker.Item;
import mods.contenttweaker.IItemRightClick;
import mods.contenttweaker.Commands;

var zsItem = VanillaFactory.createItem("zs_item");
zsItem.maxStackSize = 8;
zsItem.rarity = "rare";
zsItem.creativeTab = zsCreativeTab;
zsItem.smeltingExperience = 10;
zsItem.toolClass = "pickaxe";
zsItem.toolLevel = 5;
zsItem.beaconPayment = true;
zsItem.itemRightClick = function(stack, world, player, hand) {
    Commands.call("scoreboard players set @p name 5", player, world);
    return "Pass";
};
zsItem.register();
```