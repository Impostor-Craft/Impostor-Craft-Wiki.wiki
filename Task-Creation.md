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



To create a task you must run the command:

> /task create [task-id]

[task-id] is the id of the task. It must be unique. This will be the identifier of the task in order to add inside of your game so it is advised to use something logic. Normal players will never know the id of your tasks.

Once you have run this command, you can run the command
> /task info [task-id]

Replace [task-id] by the id of the task that you have created previously.

Now you should get a list of field and their current value. You can see in red fields that are missing, in green fields that are set and in yellow fields that are optional.

Here are all the possible fields:
field | meaning
----- | -------
`Display name`<img width=135/> | The display name of the task. It will be the display name inside of the scoreboard and also inside of the sign
`Description` | The description of the task. Use this to write how to solve the task. It can be displayed inside of the task with the `description location` field
`type` | The type of the task. There are 3 types possible: <br/> **SHORT**: Use this when your task is fast to finish <br/> **LONG**: Use this is you think that your task take a long time to finish <br/> **COMMON**: Use this if you want every crewmate of the game to do this task
`Leave sign location` | The location of the sign that users have to click in order to leave the task without completing it
`Redstone to power` | The redstone that has to be powered in order to solve the task.
`Description location` | The location of the hologram that will show the description of the task.
`Inventory` | The inventory that players will have inside of your task