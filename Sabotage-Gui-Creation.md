# Sabotage Gui Creation

## What is a sabotage gui

A sabotage gui, is a gui that you can select to be the solution of your sabotage. Take a look at [[Sabotage Creation|Sabotage Creation]] for more information.
You can run
> /ic guis

To list all available guis.

To create a new gui, you need to use the API of the plugin (unfortunately there is no other way yet to make you able to create new guis than that).

I recommend that you have a previous experience with spigot plugins creation or an experience with java.

Please note that **you must not shade the jar to your addon**, which means that user have to download ImpostorCraft separately to use your addon. To verify if that is the case, after you have done your addon, open it with an archiver, if you have fr.lockface.impostorcraft package or Impostor Craft.jar inside of your addon, then you must verify your build system so that it is not included.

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
This method will return the items that are currently inside of the inventory. It will call this method to get items when the user open the inventory and at every call to the function AbstractGui#updateInventoryPlayer(Player p)

