# Sabotage Creation

You can create your sabotage running the command:
> /sabotage create [sabotage-id]

Replace [sabotage-id] by the id of the sabotage that you want to create. It must be unique and players will never know what id you put there.

After running this command, you can run
> /task info [sabotage-id]

Replace [sabotage-id] by the id of the sabotage that you previously created.

Once you have done this command, you should see 4 fields:

Field | Description
----- | -----------
display name<img width=125/> | The display name of the sabotage, it will be displayed in the game when the sabotage occurs and in the sign that you attach the sabotage to.
type | The type of of the sabotage. There are two possible types: <br/> **potion** this type will apply any potion effect that you want. To any target that you want (crewmates, impostors or everyone in the game), you can also edit the force of the potion<br/> **end** this sabotage will end the game in 40 seconds if it is not solved by a player
solving type | The type of the solving, there are two types posible: <br/> **task** choose this if you want a task to be run in order to solve the sabotage <br/> **gui** If you want this saboage to be solved by a gui.
icon | The icon of the sabotage. In game, imposters has a gui menu that contain every sabotage possible inside of the game. Imposters can open this gui by right-clicking with their compass. The icon, is the icon that is inside of the sabotage gui.

To edit the field above, you must run the command:
> /sabotage edit [sabotage-id]

Run the command above by replacing [sabotage-id] with the id of the sabotage in order to get the help message for the command.

> /sabotage edit [sabotage-id] displayname [display-name]

Run this command to set the display name of the sabotage. It handle minecraft color codes with '&' and also spaces.

> /sabotage edit [sabotage-id] type [potion|end]

The command above will set the type of the sabotage. If you choose **end** then the type of the task will be the end game type, meaning that if no one solve the sabotage, the game ends in 40 seconds after the activation of the sabotage by an impostor. If you choose **potion**, then a gui menu is opened in order to edit the potion: <br/>
![Potion edit gui](https://i.imgur.com/NK3pjp3.png)

When you click on the potion, it will open a menu with all the potions available for your version, just simply click on the type that you want your potion to be. Your selected potion will be "glowing" so you know which potion you have selected. Just hover above a potion in order to know what type it is.

Once you have selected your potion, you are back in the main menu. If you click on the clock. It will close your inventory and ask you to type in the chat the power of the potion, you must write in chat a valid digit above 0. For example if you put **2**, and the effect type is slowness, target of the potion in game will have the effect *SLOWNESS II*.

Once you have wrote your power. Then you can click on the sword to change the players that will be affected by your potion. You have 3 choices:
* **CREWMATES** This potion effect will only target crewmates in your game
* **IMPOSTORS** This potion effect will only target impostors in your game
* **EVERYONE** This potion effect will target every player that are in the game

Hover above the sword to know which target it is. Click on the target that you want. Once you have done your selection, it goes back on the main menu. You can click on the **Validate** button or close your inventory to save your potion effect.

Please note that **dead players are not affected** by potion sabotages and potion sabotages **leave no particles** so you can't know who has been affected by a potion.