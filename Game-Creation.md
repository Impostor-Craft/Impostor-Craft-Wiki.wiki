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
To edit the display name of the color. Support minecraft colors with the character '&'. Click on <a href='https://i.imgur.com/lM6fCSW.png' target="_blank">this link</a> to get a list of available colors