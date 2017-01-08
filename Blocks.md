#Fields 
(Note: Required Fields will never have a default value, empty defaults means null)

|Name|Type|Required|Default Value|Notes|
|---|---|---|---|---|
|unlocalizedName|String|Yes||Name, should be all lowercase|
|creativeTabs|CreativeTabs|No|Misc|See [[Resources|Resources]] for info|
|fullBlock|Boolean|No|True|Can you see passed this block to those around it|
|lightOpacity|Integer|No|255 if fullBlock is true or 0|Does Light pass through|
|translucent|Boolean|No|Depends on blockMaterial|Is see through|
|lightValue|Integer|No|0|Light level of block, max 15|
|useNeighborBrightness|Boolean|No|false|True for Slabs and Stairs|
|blockHardness|Float|No|0.0|How long it takes to break|
|blockResistance|Float|No|0.0|Explosion resistance|
|enableStats|Boolean|No|True|Track number of times Block is mined|
|needsRandomTick|Boolean|No|False|Most Crops use this to grow.|
|blockSoundType|SoundType|No|Stone|See [[Resources|Resources]] for info|
|blockParticleGravity|Float|No|1.0|Fall speed of Block Break Particles|
|blockMaterial|Material|Yes||See [[Resources|Resources]] for info|
|slipperiness|Float|No|0.6|Ice's Slipperiness is 0.98|
