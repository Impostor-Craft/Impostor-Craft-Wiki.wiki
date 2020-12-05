# Task Creation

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