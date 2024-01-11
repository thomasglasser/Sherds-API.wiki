# For versions 4.0.0 and above:
All it takes to make a sherd is 2 json files and a texture.
### For Mod Developers
Datagen is highly recommended and natively supported. See `ForgeSherdDatagenSuite` for builtin NeoForge support, `FabricSherdDatagenSuite` for native Fabric support, or `SherdDatagenSuite` for other loaders, which you must implement yourself. The mod itself has an example of Forge datagen located at `dev/thomasglasser/sherdsapi/impl/data/SherdsApiDataGenerators.java`

It is recommended to `include` this API to avoid an additional download by users. This can be done with the `include` keyword on Fabric/Quilt and the [Jar-In-Jar](https://docs.neoforged.net/neogradle/docs/dependencies/jarinjar/) system on NeoForge.
### For Datapack Developers
First, go to https://jsons.thomasglasser.dev/partners/sherdsapi/sherd/ and make a file for your sherd.  
The "item" field can be any item's ResourceLocation (a.k.a. ID or Identifier), vanilla or modded (example: "minecraft:cow_spawn_egg" or "minejago:scythe_of_quakes") that will be used in the recipe.   
The "pattern" field holds the id of your pattern, which determines its texture location.   
***Your texture MUST be in a resource pack on the client located at***   
### ***assets/<pack_id>/textures/entity/decorated_pot/<**id**>.png***
Place the json file you created in a data pack at   
### ***data/<pack_id>/sherdsapi/sherd/<**id**>.json***
Lastly, add your item to the `minecraft:decorated_pot_sherds` item tag so it can be used in the recipe. For help, see https://minecraft.fandom.com/wiki/Tag   
<br>
Done! Your sherd should now be craftable and showing up in enabled worlds. Happy sherding!
<br>
## Overriding vanilla sherds
With the new system, vanilla patterns can now be overridden. Simply make a sherd json with the same item as an existing pattern and it will automatically apply your pattern instead.
Example:
```json
{
  "item": "minecraft:heart_pottery_sherd",
  "pattern": "sherdsapi:api"
}
``` 
will show the "API" pattern when the heart sherd is applied.
<br>
<br>
# For versions below 4.0.0:
With this API you can type 1 line of code and get a pattern on a pot in no time! (Item and pattern not included)

Note: You must add the item to the `minecraft:decorated_pot_sherds` tag for it to work in the recipe

This mod can be Jar-in-Jar'd so the user doesn't have to download anything.

## How to Use
Anytime after your variables are initalized, place this line of code with the item and pattern keys adjusted:
`PotteryShardRegistry.register(new ResourceLocation(MyMod.MOD_ID, "my_item"), ModPatterns.MY_PATTERN);`.
This also accepts Suppliers and RegistryObjects.
Some examples:
```java
            PotteryShardRegistry.register(new ResourceLocation("barrier"), new ResourceLocation(MOD_ID, "api"));
            PotteryShardRegistry.register(Items.LIGHT, DecoratedPotPatterns.ARCHER);
```

The item can be anything vanilla or modded that is not already registered as a pattern holder. A pattern can be applied to an unlimited number of items, but an item can only be associated with one pattern. The pattern texture **must** be located at `assets/<modid>/textures/entity/decorated_pot/<id>.png`.

### Tag It!
Make sure your item registered is part of the `minecraft:decorated_pot_sherds` tag, located at `data/minecraft/tags/items/decorated_pot_sherds.json`