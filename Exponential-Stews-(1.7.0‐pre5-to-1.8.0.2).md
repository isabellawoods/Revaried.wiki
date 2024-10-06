# <center>- Exponential Bowls -</center>
### <center>*A Guide & Documentation of the Stews - Made on 08/06/2024*</center>

## NBT Structure
- `bowl`: The root tag for exponential stews.
  - *(String)* `name`: A resource location for the bowl item. Can be any valid item id.
    - **Examples**: "minecraft:bowl" or "variants:spruce_bowl".
  - *(Integer)* `texture_id`: A integer used to determine what texture will be loaded.
    - *0 = Oak | 1 = Spruce | 2 = Birch | 3 = Jungle | 4 = Acacia | 5 = Dark Oak | 6 = Painting | 7 = Crimson | 8 = Warped | 9 = Enderwood (ender)*
- `behavior`: The root tag for stew behaviors.
  - *(String)* `id`: A resource location for the stew behavior (from registry).
    - **Default Values**: "variants:default", "variants:apply_mob_effects", "variants:clear_mob_effects", "variants:damage_entity", "variants:explode", "variants:ignite" and "variants:play_sound".
  - *(Compound)* `properties`: Individual properties for each behavior. See **Expo. Stew: Default Behaviors** below.

## Expo. Stew: Default Behaviors

### Default Behavior (`DefaultStewBehavior`):
This is the default behavior for stews -- it doesn't do anything and has no properties.

- **Registry Name**: `variants:default`
- **Name**: Default (None) (`stew_behavior.variants.default`)
- **Properties**: None

### Apply Mob Effects Behavior (`ApplyMobEffectsBehavior`):
This is the behavior used by Exponential Water Bowls and Suspicious Stew. It saves and applies effects to whoever drinks/eats it. <sup>[*effects tag can be and is used separately from the behavior*]</sup>

Only the `id` and `duration` effect properties are saved to the existing stews, but only `id` is truly necessary to make the effect work.

- **Registry Name**: `variants:apply_mob_effects`
- **Name**: Effect (`stew_behavior.variants.apply_mob_effects`)
- **Properties**:
  - *(List)* `effects`: The root tag for effects for this behavior.
    - A single effect compound tag.
      - *(String)* `id`: A resource location for the effect name.
      - *(Integer)* `duration`: An optional integer for the effect duration in ticks. Defaults to `160` ticks (8 seconds).
      - *(Integer)* `amplifier`: An optional integer for the effect amplifier. Defaults to `0`.
      - *(Boolean)* `ambient`: An optional boolean for whether the effect is ambient or not (like beacons do). Defaults to `false`.
      - *(Boolean)* `show_particles`: An optional boolean for whether to show particles or not. Defaults to `true`.
      - *(Boolean)* `show_icon`: An optional boolean for whether to show the effect icon or not. Defaults to `true`.
      - *(Boolean)* `no_counter`: An optional boolean for whether to display or not the clientside counter (?). Defaults to `false`.
      - *(List)* `curative_items`: An optional *ItemStack* list for the items this effect uses an a curative. Defaults to `[{id:"minecraft:milk_bucket",Count:1b}]`.

### Clear Mob Effects (`ClearMobEffectsBehavior`):

This is the behavior used by Exponential Milk Bowls. It uses a curative item to clear effects on the mob that drinks/eats it.

- **Registry Name**: `variants:clear_mob_effects`
- **Name**: Milk (`stew_behavior.variants.clear_mob_effects`)
- **Properties**:
  - `curative_item`: An *ItemStack* root tag that stores information about the curative item.
    - *(String)* `id`: A resource location for the item name. Defaults to `minecraft:milk_bucket`.
    - *(Byte)* `Count`: A byte that stored the stack size of this item. Defaults to `1`.
    - *(Compound)* `tag`: An optional compound that stores all the item's tags. Doesn't show up by default.

### Damage Entity (`DamageEntityBehavior`):

This behavior is unused by default. It uses a source and an amount to damage the mob eating the stew.

- **Registry Name**: `variants:damage_entity`
- **Name**: Damage Entity (`stew_behavior.variants.damage_entity`)
- **Properties**:
  - *(String)* `source`: A damage source that defines what kind of damage is applied to the mob eating the stew. The names for the sources are in snakecase (lowercase separated by underscores). Defaults to `generic`.
  - *(Compound)* `source`: A compound that defines a new damage source for the kind of damage dealt when eating the stew.
    - *(String)* `message_id`: A string identifier used to create the death message. Defaults to `generic`.
    - *(Float)* `food_exhaustion`: A float that defines how much exhaustion (saturation) this damage source should apply. Defaults to `0.1`.<sup>*[currently, it doesn't default to anything]*</sup>
    - *(Boolean)* `is_explosion`: An optional boolean that defines whether this source is from an explosion (used by blast protection, for example). Defaults to `false`.
    - *(Boolean)* `is_projectile`: An optional boolean that defines whether this source is from a projectile (used by projectile protection, for example). Defaults to `false`.
    - *(Boolean)* `is_magic`: An optional boolean that defines whether this source comes from something magic related (used by guardians applying thorns). Defaults to `false`.
    - *(Boolean)* `is_fire`: An optional boolean that defines whether this source is from fire or lava (used by fire protection, for example). Defaults to `false`.
    - *(Boolean)* `scales_with_difficulty`: An optional boolean that defines whether this source deals more damage based on difficulty. Defaults to `false`.
    - *(Boolean)* `bypasses_armor`: An optional boolean that defines whether this source goes through armor. Defaults to `false`.
    - *(Boolean)* `bypasses_invulnerability`: An optional boolean that defines whether this source goes through the `Invulnerability` tag. Defaults to `false`.
    - *(Boolean)* `bypasses_magic`: An optional boolean that defines whether this source goes through the Resistance effect. Defaults to `false`.
  - *(Float)* `amount`: A float that defines how much damage is applied to the mob eating the stew. Defaults to `1`.

#### Usable Damage Sources:
- `generic`, `in_fire`, `on_fire`, `lava`, `lightning_bolt`, `hot_floor`, `in_wall`, `fly_into_wall`, `cramming`, `drown`, `starve`, `cactus`, `fall`, `magic`, `indirect_magic`, `wither`, `anvil`, `out_of_world`, `falling_block`, `dragon_breath`, `dry_out`, `sweet_berry_bush`, `bad_respawn_point`, `sting`, `mob_attack`, `indirect_mob_attack`, `trident`, `thrown`, `thorns`, `explosion`, `redstone_poisoning`, `bluestone_poisoning`, `glowstone_poisoning`, `gunpowder_poisoning` and `explosive_blend_poisoning`.

### Explode (`ExplodeBehavior`):

This behavior is unused by default. It creates an explosion at the mob who ate the stew, using radius, set fire and mode parameters.

- **Registry Name**: `variants:explode`
- **Name**: Damage Entity (`stew_behavior.variants.explode`)
- **Properties**:
  - *(Float)* `radius`: The radius of the explosion. Defaults to `0`.
  - *(Boolean)* `create_fire`: If the explosion makes fire like bed or End crystal explosions. Defaults to `false`.
  - *(Boolean)* `spawn_effect_cloud`: If the explosion creates an area effect cloud with the effects from the `effects` tag. Defaults to `true`, but won't spawn if the tag doesn't exist.
  - *(String)* `source`: An optional damage source for this explosion. Currently, it may be bugged and may not apply. Defaults to `generic`.
  - *(Compound)* `source`: An optional damage source for this explosion. Follows the same structure as the tag of the same name in the *Damage Entity* behavior.
  - *(Enum)* `mode`: The mode for this explosion. It can be "`none`" (no block breaking), "`break`" (break and drop blocks) or "`destroy`" (break and not drop most blocks). Defaults to `none`.
  - *(Integer Array)* `pos`: An optional integer array defining where this explosion will occur. Defaults to `[0, 0, 0]`.

### Ignite (`IgniteBehavior`):

This is the behavior used by Exponential Lava and Soul Lava Bowls. It uses an integer to use as a duration in ticks to set the mob on fire for.

- **Registry Name**: `variants:ignite`
- **Name**: Lava (`stew_behavior.variants.ignite`)
- **Properties**:
  - *(Integer)* `ticks_on_fire`: An integer that defines how long the mob will be set on fire for. Defaults to `100` for Lava and `200` for Soul Lava.

### Play Sound (`PlaySoundBehavior`):

This behavior is unused by default. It plays any in-game sound using volume, pitch and category.

- **Registry Name**: `variants:play_sound`
- **Name**: Damage Entity (`stew_behavior.variants.play_sound`)
- **Properties**:
  - *(String)* `id`: A resource location for the sound to be played. Defaults to `variants:stew_behavior.play_sound.default` (an empty sound event).
  - *(Enum)* `category`: Which sound category to play this sound on. Can be `master`, `music`, `record`, `weather`, `block`, `hostile`, `neutral`, `player`, `ambient` or `voice`. Defaults to `master`.
  - *(Integer Array)* `pos`: An optional integer array defining where this sound will play. Defaults to `[0, 0, 0]`
  - *(Boolean)* `play_at_player`: Whether this sound plays from the player eating the stew. Defaults to `false`.
  - *(Float)* `volume`: The volume for this sound. Clamps to between `0` and `2147483647` and defaults to `0`.
  - *(Float)* `pitch`: The pitch for this sound. Clamps to between `0` and `2` and defaults to `0`.

## Expo. Stew: Creating Your Own
To make your own exponential stew, you will need to call this method on **FMLClientSetupEvent**. `name` is the id of the exponential stew in question, *"exponential_mushroom_stew"* for example, and `stewType` is what type of stew this is, such as *"mushroom"* for mushroom stew.

```java
VSItemModelModels.expoStew(String name, String stewType)
```

Alternatively, you can use a pre-existing stew, and use resource packs to modify the models or add new ones, and use NBT editing to, for example, change the name of the stew.

When creating a custom exponential stew, you will also need to call this method on the common load (**FMLCommonSetupEvent**), passing in your stew to make sure the model overrides will load correctly.

```java
VSUtils.makeExpoStew(Item expoStew)
```

### Crafting This Stew

When making a new stew, you will probably have to make quite a few recipes by hand. Well, Variants adds an **ExponentialStewRecipeBuilder** that makes it very easy to add new stew recipes.

ExponentialStewRecipeBuilder is a copy of **ShapelessRecipeBuilder** that takes in an *ItemStack* instead of an *Item* for the result. This allows us to add the necessary NBT data to the output of this recipe.

This is an example implementation of this class to make a recipe:
```java
package melonystudios.examples.data.recipe;

public class ExampleRecipeProviders extends RecipeProvider {
  public static Map<Item, String> BOWL_TO_NAME = new ImmutableMap.Builder<Item, String>().put("example", 10).put(...).build();

  public ExampleRecipeProviders(DataGenerator generator) {
      super(generator);
  }

  @Override
  protected void buildShapelessRecipes(Consumer<IFinishedRecipe> consumer) {
      for (Item bowl : BOWL_TO_NAME.keySet()) {
          ItemStack resultStew = new ItemStack(ExampleItems.EXPONENTIAL_EXAMPLE_STEW.get());
          CompoundNBT bowlTag = resultStew.getOrCreateTagElement("bowl");
          bowlTag.putString("name", "variants:" + BOWL_TO_NAME.get(bowl) + "_bowl");
          bowlTag.putInt("texture_id", BOWL_NAME_TO_ID.get(BOWL_TO_NAME.get(bowl)));
          CompoundNBT behaviorTag = resultStew.getOrCreateTagElement("behavior");
          behaviorTag.putString("id", behavior.getRegistryName().toString());
          behaviorTag.put("properties", behavior.writePropertiesToNBT());

          ExponentialStewRecipeBuilder.shapeless(resultStew).requires(ExampleItems.ITEM_A.get()).requires(ExampleItems.ITEM_B.get()).requires(bowl).group("example_stew").unlockedBy("has_bowl", has(bowl)).save(consumer, "example:stews/example/" + BOWL_TO_NAME.get(bowl));
      }
  }
}
```

## Expo. Stew Behavior Classes: Forge Registries
Starting with 1.7.0 Pre-Release 5, stew behaviors are now a Forge registry. With this, you will now need to make a class to register your behaviors. Here's an example of a class that can do such thing:

```java
package melonystudios.examples.stew;

import com.junethewoods.variants.item.custom.stew.StewBehavior;

public class ExampleStewBehaviors {
    public static final DeferredRegister<StewBehavior> BEHAVIORS = DeferredRegister.create(VSRegistries.STEW_BEHAVIORS, MelonyExamples.MOD_ID);

    public static final RegistryObject<StewBehavior> EXAMPLE = BEHAVIORS.register("example", () -> ExampleStewBehavior::new);
}
```

## Expo. Stew Behavior Classes: `StewBehavior`
When registering a new stew behavior, a class extending [`StewBehavior`](https://github.com/Fabricio20106/Variants/blob/forge-1.16.5/src/main/java/com/junethewoods/variants/item/custom/stew/StewBehavior.java) will be required. This class will automatically add the void method called `executeBehavior(ItemStack, World, LivingEntity)`, together with a method called `writePropertiesToNBT()`, which is where you save your classes' properties to the stew NBT.

Additionally, you will need to override a method called `getBehaviorRegistry()`, in order to get your stew behavior from registry.

Below is an example for a stew behavior class:

```java
package melonystudios.examples.stew;

public class ExampleStewBehavior extends StewBehavior {
    @Override
    public void executeBehavior(ItemStack stack, World world, LivingEntity livEntity) {
        // Your custom stew behavior here.
    }

    @Override
    public void executeFromStewNBT(ItemStack stewStack, World world, LivingEntity livEntity, CompoundNBT propertiesTag) {
        // Executes when eating the stew.
        // Has the properties tag from the stew to properly execute this behavior.
        // All Variants' stews (except the default one) use this template.
        ExampleStewBehavior exampleBehavior = new ExampleStewBehavior();
        exampleBehavior.executeBehavior(stewStack, world, livEntity)
    }

    @Override
    public CompoundNBT writePropertiesToNBT() {
        // Anything that may need to be saved to the stew's NBT is written here.
        // If you won't have anything, just return a new CompoundNBT.
        return new CompoundNBT();
    }

    @Override
    public StewBehavior getBehaviorRegistry() {
        // Returns the Forge registry entry for this behavior.
        return ExampleStewBehaviors.EXAMPLE.get();
    }
}
```

- `executeBehavior()` is called by `executeFromStewNBT()`. This method can basically do anything from setting you on fire to making you explode.

- `executeFromStewNBT()` is called upon finishing to eat this stew (before effects are applied). This is where the behavior is properly executed using the properties tag from the stew.

- `getEffects()` is an optional method that returns an array of effect instances that you may want to apply to the player. This is how `ApplyMobEffectsBehavior` applies its effects.

- `writePropertiesToNBT()` is used to write necessary or arbitrary NBT data to the stew. If nothing is needed to be written, the method can just `return new CompoundNBT()`.

- `getBehaviorRegistry` returns the Forge registry entry for this behavior. It returns `VSStewBehaviors.DEFAULT.get()` by default or when not extended.

## Expo. Stew: `ExponentialStewItem`:
[`ExponentialStewItem`](https://github.com/Fabricio20106/Variants/blob/forge-1.16.5/src/main/java/com/junethewoods/variants/item/custom/food/ExponentialStewItem.java) is the base class for all exponential stews. It contains the logic that runs `executeBehavior()` and `getEffects()` methods from [`StewBehavior`](https://github.com/Fabricio20106/Variants/blob/forge-1.16.5/src/main/java/com/junethewoods/variants/item/custom/stew/StewBehavior.java), to execute the behaviors and apply effects for Suspicious Stews and exponential stews with the `ApplyMobEffectsBehavior`.

In `ExponentialStewItem`, there aren't many methods to use, but there are some methods available:

- `getBehavior()` returns the *StewBehavior* for this stew.
- `hasBehaviorInNBT(ItemStack stewStack)` returns a boolean, depending on whether the *"stewStack"* has the `behavior` tag as a compound.
- `getBehaviorTranslation(ItemStack stewStack)` returns an *ITextComponent* for the behavior translation from NBT if it's available, or from the display name of the built-in stew behavior.
- `writeEffectToStew(ItemStack stewStack, Effect effect, int duration)` adds the *effects* tag with an "*effect*" and a "*duration*", adding this tag to *behavior/properties*.
- `writeBowl(ItemStack stewStack, Item bowlStack)` adds the `bowl` tag to the stew using the *bowlStack*.
- `writeBowlWithTextureID(ItemStack stewStack, Item bowlStack, IRandomRange textureID)` adds the `bowl` tag to the stew using the *bowlStack* as the item and the *textureID*.
- `writeBehaviorToStew(ItemStack stewStack, StewBehavior behavior, CompoundNBT properties)`
- `getBowlType(ItemStack stack)` returns an *ItemStack* of the bowl from NBT, or a vanilla Bowl if there's none in the NBT.