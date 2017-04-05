# Fields 
(Note: Required Fields will never have a default value, empty defaults means null)

|Name|Type|Required|Default Value|Notes|
|---|---|---|---|---|
|unlocalizedName|String|Yes||Name, should be all lowercase|
|creativeTabs|CreativeTabs|No|Misc|See [[Resources|Resources]] for info|
|fullBlock|boolean|No|True|Can you see passed this block to those around it|
|lightOpacity|int|No|255 if fullBlock is true or 0|Does Light pass through|
|translucent|boolean|No|false|Is see through|
|lightValue|int|No|0|Light level of block, max 15|
|blockHardness|float|No|5.0|How long it takes to break|
|blockResistance|float|No|5.0|Explosion resistance|
|toolClass|String|No|pickaxe|Tool required to Break Block|
|toolLevel|int|No|2|Tool Level required to Break Block
|blockSoundType|SoundType|No|Metal|See [[Resources|Resources]] for info|
|blockMaterial|Material|No|Iron|See [[Resources|Resources]] for info|
