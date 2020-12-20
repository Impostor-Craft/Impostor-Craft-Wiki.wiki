# Sabotage Gui Creation

## What is a sabotage gui

A sabotage gui, is a gui that you can select to be the solution of your sabotage. Take a look at [[Sabotage Creation|Sabotage Creation]] for more information.

You can run
> /ic guis

To list all available guis.

Please note that in future updates, you will be able to use these guis as tasks.

To create a new gui, you need to use the API of the plugin (unfortunately there is no other way yet to make you able to create new guis than that).

I recommend that you have a previous experience with spigot plugins creation or an experience with java.

Please note that this is a beta plugin, some slight changes may occurs in future versions.

## Rules
- **You must not shade the jar to your adon**, which means that user have to download ImpostorCraft separately to use your addon. To verify if that is the case, after you have done your adon, open it with an archiver, if you have fr.lockface.impostorcraft package or Impostor Craft.jar inside of your adon, then you must verify your build system so that it is not included.
- You can post your adon inside of the right section in discord (only with verified purchase account)
- You can post your adon into spigot, but you musk ask me to verify it before (to be sure that there is no jar included inside, otherwise there can be a huge plugin leak that is not allowed by the term of use of the plugin nor spigot).

You can find the source code of an example addon in [this repo](https://github.com/Impostor-Craft/Example-Gui).

You can also get help in our [discord](https://discord.gg/Z23h2BZ).

## Step 1 Create a blank plugin
You need to create a new blank spigot plugin. Here is the tutorial that will allow you to do it:
* For [Intellij Idea](https://www.spigotmc.org/wiki/creating-a-blank-spigot-plugin-in-intellij-idea/)
* For [Eclipse](https://www.spigotmc.org/wiki/creating-a-blank-spigot-plugin-in-eclipse/)

## Step 2 Import Impostor Craft to your plugin
You must import the Impostor Craft.jar file to your project the same way you imported spigot.

After you have done that, you must add ImpostorCraft to the dependencies of your plugin. To do that, you must add the line:
> depend: ["ImpostorCraft"]

To your plugin.yml file.

Once you have done all of these steps, your plugin.yml file should look like something like that:
```yaml
name: ExampleGui
version: 1.0.0
author: Lockface77
main: fr.lockface.examplegui.ExampleGui
api-version: 1.15
depend: ["ImpostorCraft"]
```

You can replace the api-version 1.15 to 1.13 to cross-version compatibility, but I recommend that you put here the version of your server.

## Creating your gui class

You must create a new class that extends the AbstractSabotageGui class.

### Method to implement

Once you have done that you must implements some methods:

```java
@Override
public int getRowNumber() {
    return 0;
}
```
This method return the number of rows that your inventory will have.

```java
@Override
public ItemStack[] getItemsArray() {
    return new ItemStack[0];
}
```
This method will return the items that are currently inside of the inventory. It will call this method to get items when the user open the inventory and at every call to the function AbstractGui#updateInventoryPlayer(Player p).

Be carefull, the ItemStack array returned, **must** be of size getRowNumber() * 9.

I would recommand that you create an ItemStack array as class attribute and just return this attribute.

```java
@Override
public void onClick(Player player, int slot) {

}
```
This method is called, every time the user left click inside of your inventory. The player given is the player that has clicked and  the slot, is the slot that the players has clicked.

### Useful super class methods

There are some methods of the super class AbstractSabotageGui that **must** be used:

> AbstractSabotageGui#updateInventoryPlayer(Player p)

This method will update the gui for the given player. It will take the content of your method getItemsArray and put them inside of the player's gui inventory, you must call this method every time you make a modification inside of your inventory items to make it visible for the player.

> AbstractSabotageGui#finish()

This method **must** be called when the user finish your gui to make it solved.

> AbstractGui.createGuiItem(XMaterial material, String name, String[] lore)

The class AbstractGui is the super class of the super class AbstractSabotageGui, well you only need to know that you can use createGuiItem inside of your class in order to create a new ItemStack easily. It will return an itemstack with the material given, the name of the item will be the name given and the lore equal to the lore parameter.

For example:
> createGuiItem(XMaterial.RED_WOOL, "§cRed wool", new String[]{"§aClick here"});

Will return an item stack containing a red wool. More information about XMaterial will be given below.

> AbastractGui.createGuiItem(ItemStack itemStack, String name, String[] lore)

This method is the same as above, but it will return a new ItemStack with the name and the lore given.

Usually, you more often want to use the one using XMaterial, but you can use this one if you are in modded server or if you want to use the SkullApi (more information about skullApi below).

> AbstractGui.getBlackGlassPane()

This method will return an ItemStack containing a black glass pane.

### Other usefull methods

Our plugin also allow you to create custom skulls that you can add to your guis!

You can pickup any skull from the website [minecraft-heads](https://minecraft-heads.com/custom-heads) and put it inside of your gui!

For example if you want to create a task like the O2 one, you can search for numbers inside of the search pannel: [search numbers](https://minecraft-heads.com/custom-heads/search?searchword=number) and you can find very intersting things with other stuff also.

To add your skull, simply click on the skull that you want to add and click at the bottom of the page to Other/value. It will contain the base64 of the skull data.

You then can call the static method SkullCreator.itemFromBase64("base 64 string there"), it will return the ItemStack containing your skull.

### The XMaterial API

If you want to create a cross-version adon, you can use the XMaterial API that is already present inside of the plugin. 

For more information look at [XSeries](https://www.spigotmc.org/threads/xseries-xmaterial-xparticle-xsound-xpotion-titles-actionbar-etc.378136/)

Please note that it is already present inside of the plugin and you don't need to import it another time.

### Registering your gui

To register your gui, you must call:
> SabotageGuiManager.registerGui("id of gui", YourGuiClass.class)

The id of the gui is the id that will be inside of the game (when you run /ic guis and is also the identifier of the gui in order to add it into the game), this string must be lowercase and not contain any uppercase letter nor space.

YourGuiClass must be the name of your class.

The method above has to be called in the startup of your plugin.

## Creating a new gui from scratch

Ok so now you have everything that you can do documented, but where to start in order to create your own gui?

I will show you here, step by step, how I create my guis, in this part, we will create a gui that has a block at the middle of it, this block will be a red wool at the begining, the user has to click it multiple times to make it change color, until the color become green to solve the sabotage.

What we have now is this:

```java
public class ButtonGui extends AbstractSabotageGui {

    public ButtonGui(Sabotage sabotage, Player p, RunningGame game) {
        super(sabotage, p, game);
    }

    @Override
    public int getRowNumber() {
        return 0;
    }

    @Override
    public ItemStack[] getItemsArray() {
        return new ItemStack[0];
    }

    @Override
    public void onClick(Player player, int i) {

    }
}
```

First of all, we will set the size of the gui, I want to have 3 rows inside of my gui, so I change getRowNumber so it returns 3:
```java
@Override
public int getRowNumber() {
    return 3;
}
```

Next, I will create a class attribute that will contain my item array:
```java
private ItemStack[] itemsArray = null;
```

I put null here, because I will init it inside of my constructor:
```java
public ButtonGui(Sabotage sabotage, Player p, RunningGame game) {
    super(sabotage, p, game);
    initItemsArray();
}
```

Now we need to create the initItemsArray() method:

```java
private void initItemsArray() {
    // create the item array to be the size of getRowNumber * 9
    itemsArray = new ItemStack[getRowNumber() * 9];

    // we fill the itemsArray with black glass panes
    for (int i = 0; i < itemsArray.length; i++)
        itemsArray[i] = getBlackGlassPane();

    // we put our red wool at the middle of the chest:
    itemsArray[13] = createGuiItem(XMaterial.RED_WOOL, "", new String[0]);
    // we create it with the method createGuiItem, as material we put our red wool an empty name and an empty lore.
}
```

We change our getItemsArray method so it return our itemsArray:
```java
@Override
public ItemStack[] getItemsArray() {
    return itemsArray;
}
```

Now we need to handle clicks of the user. He must click 4 times on the wool to finish the task. We will create a click int class attribute inside of our class:
```java
private int clicks = 4
```
We init this attribute at 4, because 4 is our red wool, at each clicks, we will remove one from this attribute and put the right wool instead (orange, then yellow, then green, then when user click, it is finished).

Now we need to change the onClick method:

```java
@Override
public void onClick(Player player, int slot) {
    // we ignore all clicks that are not on our wool (the wool slot is 13):
    if (slot == 13) {
        // we remove 1 from clicks
        clicks--;
            
        // we change our itemsArray so he is on the right wool
        switch (clicks) {
            case 3:
                // the orange wool
                itemsArray[13] = createGuiItem(XMaterial.ORANGE_WOOL, "", new String[0]);
                break;
            case 2:
                // the yellow wool
                itemsArray[13] = createGuiItem(XMaterial.YELLOW_WOOL, "", new String[0]);
                break;
            case 1:
                // the green wool
                itemsArray[13] = createGuiItem(XMaterial.GREEN_WOOL, "", new String[0]);
                break;
            case 0:
                // case 0, it mean that he has done his 4 clicks and the task is finished
                finish();
                // we return because we don't need to go further
                return;
        }
            
        // we update the inventory for the player so he is able to see the changes to his wool
        // please note that in the 0 case, we return when the task is finished, because we must not update if it is
        // finished (the inventory of the player is closed)
        updateInventoryPlayer(player);
    }
}
```
Now, we have finished our class, it must look like this:

```java
import fr.lockface.impostorcraft.compatibility.material.XMaterial;
import fr.lockface.impostorcraft.game.runninggame.RunningGame;
import fr.lockface.impostorcraft.game.sabotage.Sabotage;
import fr.lockface.impostorcraft.gui.sabotagegui.AbstractSabotageGui;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

public class ButtonGui extends AbstractSabotageGui {

    private ItemStack[] itemsArray = null;
    private int clicks = 4;

    public ButtonGui(Sabotage sabotage, Player p, RunningGame game) {
        super(sabotage, p, game);
        initItemsArray();
    }

    private void initItemsArray() {
        // create the item array to be the size of getRowNumber * 9
        itemsArray = new ItemStack[getRowNumber() * 9];

        // we fill the itemsArray with black glass panes
        for (int i = 0; i < itemsArray.length; i++)
            itemsArray[i] = getBlackGlassPane();

        // we put our red wool at the middle of the chest:
        itemsArray[13] = createGuiItem(XMaterial.RED_WOOL, "", new String[0]);
        // we create it with the method createGuiItem, as material we put our red wool an empty name and an empty lore.
    }

    @Override
    public int getRowNumber() {
        return 3;
    }

    @Override
    public ItemStack[] getItemsArray() {
        return itemsArray;
    }

    @Override
    public void onClick(Player player, int slot) {
        // we ignore all clicks that are not on our wool (the wool slot is 13):
        if (slot == 13) {
            // we remove 1 from clicks
            clicks--;

            // we change our itemsArray so he is on the right wool
            switch (clicks) {
                case 3:
                    // the orange wool
                    itemsArray[13] = createGuiItem(XMaterial.ORANGE_WOOL, "", new String[0]);
                    break;
                case 2:
                    // the yellow wool
                    itemsArray[13] = createGuiItem(XMaterial.YELLOW_WOOL, "", new String[0]);
                    break;
                case 1:
                    // the green wool
                    itemsArray[13] = createGuiItem(XMaterial.GREEN_WOOL, "", new String[0]);
                    break;
                case 0:
                    // case 0, it mean that he has done his 4 clicks and the task is finished
                    finish();
                    // we return because we don't need to go further
                    return;
            }

            // we update the inventory for the player so he is able to see the changes to his wool
            // please note that in the 0 case, we return when the task is finished, because we must not update if it is
            // finished (the inventory of the player is closed)
            updateInventoryPlayer(player);
        }
    }
}
```

Once we have finished our gui, we must register it inside of the SabotageGuisManager.

To do that, we go back to our main class and add the lign into the onEnable method:
```java
SabotageGuisManager.registerGui("button", ButtonGui.class);
```

To register gui, you can replace *"button"* to any id that you want, and *ButtonGui* has to be replaced by the name of your class.

The *onEnable* method should look like something like that:
```java
@Override
public void onEnable() {
    SabotageGuisManager.registerGui("button", ButtonGui.class);
}
```

## Test your gui

Once you have finished your gui, you can compile your addon and put it inside of your plugin folder with the plugin ImpostorCraft and all his dependencies.

Run the command:
> /ic guis

And your gui should appear:

![Gui List](https://i.imgur.com/fqhSEWF.png)

You can then test your gui with the command:
> /ic testgui id

Replace id by the id of your gui (here button).

![Finished Gui](https://i.imgur.com/PK2yw43.png)

And here we have our gui :+1: 

You can also set the solving of a sabotage to your new gui gui:

> /sabotage edit [sabotage-id] setsolving gui [gui-id]

Replace gui-id by the id of the gui that you just created (here button).