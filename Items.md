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