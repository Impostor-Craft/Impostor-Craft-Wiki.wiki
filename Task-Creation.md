# Task Creation

## Task system explained

The task system is made in a way that **you** can create your own task. To be short, your task is composed of two main things:
* A zone
* A redstone dust to power

The *zone*, is a worldedit selection, which contain all your task. When a players join the task. There is a copy of the "zone" that is pasted at a certain place that we call globalpastelocation (will explain more about it later). But you can think the "zone" like if someone did a //copy of your zone and then a //paste to paste it specially for the player.

The *Redstone dust to power*, is a redstone dust that you place inside of your "zone" and you select it with the plugin. Once it is selected, the user have to find a way to power this redstone to solve the task.

Please also note that **entities are copied** inside of the *zone*. So you can do tasks like for example fish the zombie.

#### Example of possible tasks:

* Click on button: You create a cell with a button and a redstone dust below this button, when the user click on the button, it power the redstone dust and solve the task.
* Push the minecart: The user has to push a minecart that will end up in a detector rail, below this detector rail there is the redstone dust that will end the task.

## How to create a task

Now that you understand the task system (I hope), I will show you exactly how it is done in this part. If you have any question, feel free to join the discord, I will be happy to help.

To create a task you must run the command:

> /task create [task-id]

[task-id] is the id of the task. It must be unique. This will be the identifier of the task in order to add inside of your game so it is advised to use something logic. Contrary to the game, normal players will never know the id of your tasks.

Once you have run this command, you can run the command
> /task info [task-id]

Replace [task-id] by the id of the task that you have created previously.

Now you should get a list of field and their current value. You can see in red fields that are missing, in green fields that are set and in yellow fields that are optional.

Here are all the possible fields:
field | meaning
----- | -------
`Display name`<img width=135/> | The display name of the task. It will be the display name inside of the scoreboard and also inside of the sign in-game and as well in the description hologram of the task.
`Description` | The description of the task. Use this to write how to solve the task. It can be displayed inside of the task with the `description location` hologram.
`type` | The type of the task. There are 3 types possible: <br/> **SHORT**: Use this when your task is fast to finish <br/> **LONG**: Use this is you think that your task take a long time to finish <br/> **COMMON**: Use this if you want every crewmate of the game to do this task
`Leave sign location` | The location of the sign that users have to click in order to leave the task without completing it
`Zone` | The *zone* of the task that will be copied and pasted when a player join the task.
`Spawn location` | The location where the player will spawn inside of the task
`Redstone to power` | The redstone that has to be powered in order to solve the task.
`Description location` | The location of the hologram that will show the description of the task.
`Inventory` | The inventory that players will have inside of your task

You can edit every field with the command
> /task edit [task-id]

Running `/task edit` without argument will display you the help message for the command and explain what is in the above table. For all the commands below, you have to replace [task-id] by the id of the task you created with /task create.

> /task edit [task-id] displayname [new-display-name]

Change the display name of the task. [new-display-name] handle minecraft colors with the '&' sign and handle also spaces. I would advise to not get a display name longer than 12 characters.

> /task edit [task-id] description [new-desc]

Change the description of the task. [new-desc] handle minecraft colors with the '&' sign and also spaces. It also handles newlines with ':n'. For example if I write: &cYou have to:nClick on the button.
It will look like this:
![Click on button](https://i.imgur.com/ZhA4fnd.png)

> /task edit [task-id] type [type-id]

Edit the type of the task. For [type-id] only values between [1-3] are accepted. Here are the possible types:
1. Set the type of the task to **SHORT**
2. Set the type of the task to **LONG**
3. Set the type of the task to **COMMON**

> /task edit [task-id] leavesign

After running this command, you must right click on the sign that you want to be the leave sign of the task. Be carefull **this must be set before the zone**

> /task edit [task-id] zone

You must do a worldedit selection (left click with the wooden axe on the first position of your *zone* and right click on the second, your selection must cover all blocks that will be pasted during your task). After your selection is done, you can run the command `/task edit [task-id] zone` to put your worledit selection to be the zone of your task.

> /task edit [task-id] descriptionlocation

This will set the hologram that will contain the description of your task. This hologram is placed below your feets.

> /task edit [task-id] removedescriptionlocation

This will remove the description location.

> /task edit [task-id] spawnlocation

This will set the location of the spawn of the task to your current location.

> /task edit [task-id] powerredstone

After executing this command, you must right click on the redstone dust that has to be powered in order to solve the task.

> /task edit [task-id] inventory

This will set the inventory that players will have inside of your task to your current inventory.

On you have done all of these commands you can run again the command
> /task info [task-id]

And everything should be set up like in this screenshot: <br/>

![Everything finished](https://i.imgur.com/3xSKFCD.png)

## How to test you task

In order to test your task. You must first set the `global paste location`. Which can be set with this command:
> /ic setglobalpastelocation

**BE CAREFUL**, this location and around, is the location that the *zone* of your task will be pasted! So there must be no builds around.

Once you have set this location, you can run the command
> /task test [task-id]

To test your task. If something is wrong and you can't leave the task with the sign nor finish it. You can run the command:
> /icg leave

In order to leave your task.

## How to add your task into the game

Once you have finished creating your task and you are happy about it. You must place a sign inside of your game map and run the command:
> /ic edit [game-id] addtask [task-id]

Replace [game-id] by the id of the game that you want to add the task to, and replace [task-id] by the id of the task that you just created. Then you just right click on the sign that you have placed and it will be the that players have to right click in order to join the task.

Once you clicked it should look like something like this:
![Task added to game](https://i.imgur.com/0wOqWDY.png)