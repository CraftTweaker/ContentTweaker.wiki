#Fields 
(Note: Required Fields will never have a default value, empty defaults means null)

|Name|Type|Required|Default Value|Notes|
|---|---|---|---|---|
|unlocalizedName|String|Yes|||
|creativeTabs|CreativeTabs|No|Misc|See [[Resources|Resources]] for info|
|fullBlock|Boolean|No|True||
|lightOpacity|Integer|No|255 if fullBlock is true or 0||
|translucent|Boolean|No|Depends on blockMaterial||
|useNeighborBrightness|Boolean|No|false|True for Slabs and Stairs|
|blockHardness|Float|No|0.0|How long it takes to break|
|blockResistance|Float|No|0.0|Explosion resistance|
|enableStats|Boolean|No|True|Track number of times Block is mined|
|needsRandomTick|Boolean|No|False|Most Crops use this to grow.|
|blockSoundType|SoundType|No|Stone|See [[Resources|Resources]] for info|
|blockParticleGravity|Float|No|1.0|Fall speed of Block Break Particles|
|blockMaterial|Material|Yes||See [[Resources|Resources]] for info|
|slipperiness|Float|No|0.6|Ice's Slipperiness is 0.98|
