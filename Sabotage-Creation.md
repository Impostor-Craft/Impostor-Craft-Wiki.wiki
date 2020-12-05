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
display name<img width=135/> | The display name of the sabotage, it will be displayed in the game when the sabotage occurs and in the sign that you attach the sabotage to.
type | The type of of the sabotage. There are two possible types: <br/> **potion** this type will apply any potion effect that you want. To any target that you want (crewmates, impostors or everyone in the game), you can also edit the force of the potion<br/> **end** this sabotage will end the game in 40 seconds if it is not solved by a player
solving type | The type of the solving, there are two types posible: <br/> **task** choose this if you want a task to be run in order to solve the sabotage <br/> **gui** If you want this saboage to be solved by a gui.
icon | The icon of the sabotage. In game, imposters has a gui menu that contain every sabotage possible inside of the game. Imposters can open this gui by right-clicking with their compass. The icon, is the icon that is inside of the sabotage gui.

