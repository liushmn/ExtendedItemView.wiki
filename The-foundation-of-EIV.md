EIV has many unique key principles you should know before you start adding your integration. This section will teach you about the most important ones.

## The SlotContent

In EIV everything concerning recipe content is handled via a class called `SlotContent`.
It is a representation of all itemstacks a slot holds. The content is constantly ticked while a the player is looking at a recipe to achieve an overview over the possible in- & outputs.
To wrap your ingredients and results (items, itemstacks, list of items, ...) just call `SlotContent.of();`

## Slot dependencies

If there is a slot that should not tick independantly you can bind it as a dependant slot:

```java
    @Override
    public void bindSlots(RecipeViewMenu.SlotFillContext slotFillContext) {

        //...

        slotFillContext.bindDepedantSlot(0, this.input::index, this.input2);

    }
```

The method requires an integer supplier which tells the `SlotContent` at which position it is currently ticking.
In this case we are using the current index of `this.input` as the the index for `this.input2`. So they are always synchronized.

## Stack-Sensitives

Stack-Sensitives are "item-variants" that only differ in their itemstacks' components.<br>
Vanilla examples are: _Enchanted Books, Potions, Tipped Arrows..._<br>
<br>
If you want to add your own "item-variants" to the ItemView-overlay simply call `ItemView.addStackSensitive();` in a reload callback (`ItemView.addReloadCallback();`).<br>
<br>
You can also exclude items from the overlay by calling `ItemView.excludeItem();` This method does not need to be called in a reload callback, since it's only client-side.

## Gui Blockings

To wrap the item overlay as smooth as possible around existing gui elements, we need a way to tell EIV which elements are currently present and should block the overlay from rendering above. <br>
Therefore, the concept of **Gui Blockings** was introduced.

Examples of vanilla **Gui Blockings** are: Potion effects, The Recipe Book, ...

To add you own Gui Blocking simply call `OverlayManager.INSTANCE.setGuiBlocking()` and provide it with an instance of `BlockingGuiComponent`.
```java

    OverlayManager.INSTANCE.setGuiBlocking(new BlockingGuiComponent(
            Identifier.withDefaultNamespace("id", x, y, width, height
    ));

```

**Gui Blockings** are cached as long as they are not removed or replaced. So make sure to clean up your blockings when no longer needed.