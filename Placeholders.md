## This page is outdated and only complies to v1.0. New documentation is located [here](https://github.com/boomboompower/TextDisplayer/wiki) - Placeholders may/may not still work in newer versions


## Introduction
What are placeholders? They are specific messages that get replaced with other things. Such as how `{USERNAME}` will be replaced with the players username.

Developers can easily add their own placeholders, a tutorial is listed below. It is important to know that any loaded-in placeholders are called last, meaning after custom placeholders will be used AFTER the built-in ones are done, this may change in the future.

## List of mods that register custom Placeholders
* [SkywarsAddon](https://github.com/boomboompower/TD-SkywarsAddon)

## Built in placeholders
Below is a list of all default placeholders
```
{USERNAME} - The players username
{HEALTH} - The players health (in half hearts)
{HUNGER} - The players hunger level

{X} - X location of the player
{Y} - Y location of the player
{Z} - Z location of the player

{SERVERNAME} - The current connected servers name (in your multiplayer tab)
{SERVERIP} - The current connected servers ip address
{PLAYERCOUNT} - Amount of players in the world
```

The rest are inventory based
```
{HAND_NAME} - Name of the item in your hand
{HAND_AMOUNT} - Stack size of the item in your hand
{HAND_DURA} - Current durability of the item in your hand
{HAND_MAX} - The max durability of the item in your hand

{ARMOR_HEAD_NAME} - Displayname of your helmet
{ARMOR_HEAD_DURA} - Current durability of your helmet
{ARMOR_HEAD_MAX} - Max durability of your helmet

{ARMOR_CHEST_NAME} - Displayname of your chestplate
{ARMOR_CHEST_DURA} - Current durability of your chestplate
{ARMOR_CHEST_MAX} - Max durability of your chestplate

{ARMOR_LEGS_NAME} - Displayname of your leggings
{ARMOR_LEGS_DURA} - Current durability of your leggings
{ARMOR_LEGS_MAX} - Max durability of your leggings

{ARMOR_BOOTS_NAME} - Displayname of your boots
{ARMOR_BOOTS_DURA} - Current durability of your boots
{ARMOR_BOOTS_MAX} - Max durability of your boots
```
## Updating
The current way to register a placeholder (as of **v1.0**) will most likely be moved to a method instead of a field to make it impossible to unregister another already registered placeholder (or clear them all), as well as making sure two don't overlap. However at the moment there are no plans to do so.

## Adding a placeholder
Placeholders are (as of **v1.0**) are automatically registered as soon as an instance of the Placeholder class is created.

The following shall allow you to create a `{MESSAGE}` placeholder

`new Placeholder("message", "Hey, you found my message!");`

See, pretty simple right!
The second argument can be any object, but it's replaced using the objects `#toString` method.

Of course you can add special replacements, there is also a `Placeholder#setReplacement(Object);` method that allows you to update your placeholders string.

Lets show an example of a placeholder that might be updated.

```
public class MyClass {

    private Placeholder myPlaceholder;
    private int aNumber = 0;

    public MyClass() {
        /*
         * First argument is the placeholder, in this case
         * it would become {NUMBER}. Second argument is what it
         * be replaced with by default. We are setting it as 0.
         */
        myPlaceholder = new Placeholder("number", 0);
    }

    /*
     * Updates every tick, so the text will be updated 20
     * times a second, the change will be noticeable.
     */
    @SubscribeEvent
    public void onTick(TickEvent.ClientTickEvent event) {
        myPlaceholder.setReplacement(this.aNumber++ < 1000 ? this.aNumber++ : this.aNumber = 0); // Will set the replacement as an incrementing number that will be set to 0 if it goes over 1000
    }
}
```

(Sure that isn't a great example but you get the point)