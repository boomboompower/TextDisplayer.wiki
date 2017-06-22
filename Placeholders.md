## Introduction
What are placeholders? They are specific messages that get replaced with other things. Such as how `{USERNAME}` will be replaced with the players username.

Developers can easily add their own placeholders, a tutorial is listed below.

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

    public MyClass() {
        myPlaceholder = new Placeholder("type", Minecraft.getMinecraft().thePlayer.getName());
    }

    @SubscribeEvent
    public void onTick(TickEvent.ClientTickEvent event) {
        myPlaceholder.setReplacement(event.type); // Will set the replacement as the tick type
    }
}
```

(Sure that isn't a great example but you get the point)