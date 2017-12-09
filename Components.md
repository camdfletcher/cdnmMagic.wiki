<p align="center"><img src="https://i.imgur.com/a7KoLRc.png"/></p>

# Components of the API 🔧 

Everything in the project is structured under one parent "registry" (`IMagicRegistry`), right out of the box the plugin will boot into the default `SimpleMagicRegistry`.

The default registry contains all the pre-packaged test spells and potions, if you plan on implementing your own items you will need to either **a) Create a custom registry for your items specifically** or **b) Override/clear the existing registry and add your own items from there.**

> Note: It's recommended that you create your own registry if you have any plans to load/save items and their data anywhere that isn't directly hardcoded into your plugin, e.g. a database or a yaml file

### Hierarchy of components
<pre>
▶ IMagicRegistry (holds all data regarding loaded items)
  ▶ MagicItem and ConsumableMagicItem (skeleton for others to implement types of items e.g. potions, spells)
    ▶ SpellItem (customized class with all functionality inherited from MagicItem)
      ▶ Spell1 (a custom spell class with completely unique features)
      ▶ Spell2
      ▶ Spell3
    ▶ PotionItem (customized class with all functionality inherited from MagicItem)
      ▶ Potion1 (a custom potion class with completely unique features)
      ▶ Potion2
      ▶ Potion3
</pre>

## Example implementation 📦 
> Note: Be sure to read the documentation for each of these components within the plugin for a deeper understanding of what each function of the class is for.

### IMagicRegistry
```java
public final class CustomMagicRegistry implements IMagicRegistry {

    @Override
    public void loadMagic() { ... }

    @Override
    public void unloadMagic() { ... }

    @Override
    public Set<MagicItem> getItems() { ... }

    @Override
    public Optional<MagicItem> getItem(String identifier) { ... }

    @Override
    public Optional<MagicItem> getItem(ItemStack item) { ... }

    @Override
    public boolean isMagicItem(ItemStack item) { ... }

}
```

And don't forget to set the registry that will be used by the plugin in the main class

`Magic.get().setRegistry(IMagicRegistry registry);`

You can access the registry at any time as well using

`Magic.get().getRegistry();`

***

### MagicItem / ConsumableMagicItem
```java
// Consumable items just come packaged with a method to handle their removal
public abstract class SpellItem extends ConsumableMagicItem {

    private DyeColor color;

    public SpellItem(String identifier, String displayName, long cooldown, DyeColor color, String... description)
    {
        super(MagicItemType.ITEMSTACK, identifier, displayName, cooldown, description);
        this.color = color;
    }

    @Override
    public void onConsumption(Player player, ItemStack consumed) {...}

    @Override
    public ItemStack generateItemStack(Player player, int amount) {...}

}
```

Add whatever relevant information you need into the constructor in order to make your life easier. Keep in mind this structure is designed to make it _easy_ for you to implement new spells/potions/items, do whatever you think would help in achieving that goal here.

All subsequent classes that extend your custom MagicItem instance will inherit any methods placed in here with the appropriate accessor

All overrides are also _optional_ (seeing as the class is abstract), overriding methods in this class will effectively perform the function globally when called upon in items that inherit this class. To make your life easier I would recommend handling any consumption/itemstack generation in here, as they won't differ much if at all between implementations. _(Anything that is not overridden in this class will be handled custom PER ITEM that inherits this class)_

***

### JuggernautSpell
```java
public class JuggernautSpell extends SpellItem {

    public JuggernautSpell()
    {
        super("juggernaut", // identifier
                "&6&lJuggernaut Spell", // display name
                TimeUnit.MINUTES.toMillis(2), // cooldown
                DyeColor.ORANGE, // dye color (spell specific)
                "&fInstantly gain an &c&lEPIC &eStrength III", // descriptions
                "&fboost when consumed! But beware! You will also",
                "&freceive a &2&lDEBUFF &fwhile the Strength is active!"
        );
    }

    @Override
    public boolean canCast(Player player) {...}

    @Override
    public void onCast(Player player) {...}

```

Don't forget that in order for your spell to be registered and recognizable by the plugin in game/via command it MUST be registered through your registry (custom or default)

You can register a spell (or any magic item) by adding it to the `MAGIC_ITEMS` list in the `IMagicRegistry` class in the `loadMagic()` method 👍 