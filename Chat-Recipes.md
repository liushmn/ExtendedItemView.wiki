In the newest versions of EIV, the player can share recipes with other players by clicking on the share button next to a recipe in the recipe-view.<br>
<br>
If you want to implement 'share-functionality' for custom recipe types, take a look at the following steps.

## Adjusting the recipe type

To enable recipe-share you first need to override some methods in your instance of `IEivRecipeViewType`.

```java

    @Override
    public boolean supportsRecipeShare() {
        return true; // Here you explicitly enable share-functionality
    }

    @Override
    public ShareButtonPosition getShareButtonLocation() {
        return new ShareButtonPosition(x, y); // Only override this method if you're unhappy with the default share-button location

    @Override
    public ChatRecipeBackground getChatRecipeBackground() {
        return new ChatRecipeBackground(CHAT_BACKGROUND, x, y, width, height); // Tell EIV which texture should be used as the background texture
    }

    @Override
    public void placeChatSlots(RecipeChatEmbedding.SlotDefinition slotDefinition) {

        // Tell EIV where the slots of your chat-recipe should appear 
        // (the locations might differ from the ones defined in the placeSlots() method due to different background textures, etc...)

        //Input Slot
        slotDefinition.addSlot(id, x, y);


        //Result Slot
        slotDefinition.addSlot(id, x, y);

    }

```

## Adjusting the recipe

