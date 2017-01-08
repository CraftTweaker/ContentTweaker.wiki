JSON is only supported here due to CraftTweaker already having an ItemStack version. 
There is no specific Deserializer for ItemStacks, this is just a building block for other series which require ItemStacks.

# Fields
|Name|Type|Required|Default Value|Notes|
|---|---|---|---|---|
|registryName|ResourceLocation|Yes|||
|metadata|Integer|No|0||
|amount|Integer|No|1||

# JSON
```JSON    
{
    "registryName":"minecraft:stick",
    "metadata": 0,
    "amount": 64
}
```
