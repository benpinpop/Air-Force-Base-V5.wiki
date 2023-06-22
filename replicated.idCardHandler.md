## idCardHandler Module Documentation

The `idCardHandler` module is intended for informing the server whether a user receives an ID Card (VIP, Special Access), and which tool to give the user.

You can require the fetch module from the code below:

### Usage


   ```lua
   local idCardHandler = require(game:GetService("ReplicatedStorage").replicatedFramework.modules.idCardHandler)
   ```

### Methods

The `idCardHandler` module provides the following method:

#### idCardHandler.checkIfUserGetsSpecialCard(player: Player)
Checks if the `player` qualifies for a special card based on their rank in a group. The method compares the player's rank in the group specified in `idCards.groupId` with the rank requirements defined in `idCards.groups`. If the player's rank falls within the specified range for a card type, the corresponding card instance from `idCards.cardInstances` is returned.

```lua
local specialCard = idCardHandler.checkIfUserGetsSpecialCard(player)
if specialCard then
    -- Do something with the special card
else
    -- Player does not qualify for a special card
end
```

### Notes

- This module can only be accessed by the server, while it is available within the replicated storage. 