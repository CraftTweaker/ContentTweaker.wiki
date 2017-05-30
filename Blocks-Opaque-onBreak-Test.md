Test Script specifically built to test translucent blocks with a custom creative tab and an onBreak method

    import mods.contenttweaker.VanillaFactory;
    import mods.contenttweaker.Block;
    import mods.contenttweaker.CreativeTab;

    var antiIceCreativeTab = VanillaFactory.createCreativeTab("zs_tab", <minecraft:ice>);
    antiIceCreativeTab.register();

    var antiIceBlock = VanillaFactory.createBlock("anti_ice", <material:ice>);
    antiIceBlock.creativeTab = antiIceCreativeTab;
    antiIceBlock.lightOpacity = 3;
    antiIceBlock.blockLayer = "TRANSLUCENT";
    antiIceBlock.lightValue = 0;
    antiIceBlock.blockHardness = 5.0;
    antiIceBlock.blockResistance = 5.0;
    antiIceBlock.toolClass = "pickaxe";
    antiIceBlock.toolLevel = 0;
    antiIceBlock.blockSoundType = <soundtype:snow>;
    antiIceBlock.slipperiness = 0.1;
    antiIceBlock.onBlockBreak = function(world, blockPos, blockState) {
        world.setBlockState(<block:minecraft:lava>, blockPos);
    };
    antiIceBlock.register();