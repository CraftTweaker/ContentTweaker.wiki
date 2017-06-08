# Fields 
(Note: Required Fields will never have a default value, empty defaults means null)

|Name|Type|Required|Default Value|Notes|
|---|---|---|---|---|
|unlocalizedName|String|Yes||Name, should be all lowercase|
|creativeTab|CreativeTabs|No|Misc|See [[Resources|Resources]] for info|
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
|enumBlockRenderType|EnumBlockRenderType|No|"MODEL"|See [[Models|Models]] for info|
|slipperiness|float|No|0.6f|Ice blocks are 0.98f|
|onBlockPlace|IBlockAction|No||Called when Block is placed. See [[Functions|Functions]] for more info|
|onBlockBreak|IBlockAction|No||Called when Block is broken. See [[Functions|Functions]] for more info|
|blockLayer|BlockRenderLayer|No|"SOLID"|See [[Models|Models]] for info|


# Sample Block
```
import mods.contenttweaker.VanillaFactory;
import mods.contenttweaker.Block;

var zsBlock = VanillaFactory.createBlock("zs_block", <material:iron>);
zsBlock.creativeTab = zsCreativeTab;
zsBlock.fullBlock = true;
zsBlock.lightOpacity = 255;
zsBlock.translucent = true;
zsBlock.lightValue = 1.0;
zsBlock.blockHardness = 5.0;
zsBlock.blockResistance = 5.0;
zsBlock.toolClass = "pickaxe";
zsBlock.toolLevel = 2;
zsBlock.blockSoundType = <soundtype:metal>;
zsBlock.register();
```
