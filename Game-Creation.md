# Game creation

To create a game, you must run the command
> /ic create [game-id]

And replace game-id by the id of your game. It must be unique. [game-id] is the id of the game that user will use to join or host the game.

After that, run the command
> /ic info [game-id]

Replace [game-id] by the id of the game previously created. This will give you info about your current game and everything that you have to setup.

This will contain the fields:
Field | Meaning
----- | -------
`display name`<img width=200/> | The display name of the game, it will be shown inside of the scoreboard while in game.
`lobby location` | The location of the lobby. It is the location that users will be teleported when they join/host the game until it starts.
`spawn location` | The location of the spawn of the game. It is the location that all the players are teleported at the start of the game (when the host run the command /icg start).
`buzzer location` | The location that players will be teleported when an emergency meeting occurs. (emergency meetings occurs when someone click on the buzzer block, or a dead body is reported).
`buzzer block location` | When someone click on this block during the game it starts an emergency meeting. It is also the block that users have to click in order to open the voting menu.
`Tasks` | The amount of tasks that the game has
`Sabotages` | The amount of sabotage that you have added to the game

You can now edit your game with the command

> /ic edit [game-id] [field]

Running `/ic edit` without arguments display you the help message.

To set everything you must run the commands (in the order that you want):

> /ic edit [game-id] displayname

To edit the display name of the game. Support minecraft colors with the character '&'. Here is the list of minecraft color codes:
![Minecraft color codes](https://i.imgur.com/lM6fCSW.png)

> /ic edit [game-id] lobbylocation

Will set the location of the lobby of the game to your current location.

> /ic edit spawnlocation

Will set the location of the game spawn to your current location.

> /ic edit buzzerlocation

Will set the buzzer location to your current location

> /ic edit [game-id] setbuzzerblock

After executing this command, you can right click on the block that you want to be the "buzzer" of the game. When in game players can right click on this block to start an emergency meeting, or during emergency meeting, they can vote by clicking on this block.

> /ic edit [game-id] addtask [task-id]

Replace [task-id] by the id of a task. After running this command, right click on the sign that you want to add the task. You can add multiple times the same task to the game. For more information read documentation about tasks.

> /ic edit [game-id] addsabotage [sabotage-id]

Replace [sabotage-id] by the id of the sabotage that you created before. After running this command, right click on a sign. When the sabotage occurs, players will have to go to the sign that you clicked to solve the sabotage. Once you clicked on the sign, it also add the sabotage inside of the sabotage menu of impostors. For the actual version of the plugin, it is recommended to have only 1 time a sabotage per game. For more information about sabotages, read documentation about sabotages.

Once you have setup everything with the above commands, you can run again the command:
> /ic info [game-id]

Everything should have changed and you can run the following commands in order to check your locations:

> /ic info [game-id] lobbylocation

To teleport to the lobby location of the game.

> /ic info [game-id] spawnlocation

To teleport to the spawn location of the game.

> /ic info [game-id] buzzerloction

To teleport to the buzzer location of the game.

> /ic info [game-id] buzzerblocklocation

To teleport to the location of the buzzer.