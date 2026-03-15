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

After modifying the recipe type you need to do some stuff in your instance of `IEivViewRecipe` before things can work perfectly.

```java

    @Override
    public void renderChatRecipeBackground(RecipeChatEmbedding.ChatRecipeRenderer renderer, GuiGraphics guiGraphics, int mouseX, int mouseY, float partialTicks) {

        // Do some background rendering here (most of the time the default method should be enough)

    }

    @Override
    public void renderRecipeInChat(RecipeChatEmbedding.ChatRecipeRenderer renderer, GuiGraphics guiGraphics, int mouseX, int mouseY, float partialTicks) {
        // Do some rendering here
        // IMPORTANT: Use the rendering methods of the provided ChatRecipeRenderer if possible since correct alpha rendering is only done via these methods
    }


    @Override
    public int getSenderXPosition() {
        return x; // Here you can modify the X-Position of the sender string
    }

    @Override
    public int getSenderYPosition() {
        return y; // Here you can modify the Y-Position of the sender string
    }

    @Override
    public IEivViewRecipe asChatCopy() {
        return new YourCustomRecipe(); // The only required method: You need to implement a copy method, so the chat recipe can be added correctly
                                       // Use builtin copy methods of SlotContent, AnimationTickers, etc... when you need to copy them
    }

```