# Description

The kickHandler is a top-level module providing kick functions to back-end modules to remove exploiters or exceptions. After kicking a user three times, they will be automatically banned from the game. The kickHandler is meant to **not have false positives,** while they are still possible. Any false kicks should be reported to any developer immediately as they are on a permanent record and will not change without developer code execution. 

# Error Code Documentation
**Any codes that COULD have false positives are indicated below with "FALSE POSITIVE POSSIBILITY."**

- R1: - Not authorized to use radio, attempting to send a message through remote.
- R2: - Attempting to get a cache of a channel but is not allowed to broadcast on any channels. 
- R3 - Attempting to set callsign as blank or over 5 characters.
- R4 - Attempting to bypass distress radio cooldown **or** (DEBUG: MESSAGE IS NIL AND ISDISTRESSMESSAGE IS NIL/FALSE) - **FALSE POSITIVE POSSIBILITY**

# KickHandler falsely bans a user

If a user needs their data cleared and headquarters is absolutely clear that it isn't a false ban, they are to direct a developer to run the following code into the development console. 

```lua
local playerUserId = INPUTUSERIDHERE
local DataStoreService = game:GetService("DataStoreService")
local kickDataStore = DataStoreService:GetDataStore("kickDataStore")
kickDataStore:RemoveAsync(playerUserId)
```

# Function Documentation
### kickHandler.kickUser(player: Player, errorCode: string) 
Kicks the user from the game with the provided errorCode, logging it into a datastore.

**Usage:**
```lua
kickHandler.kickUser(game.Players.benpinpop,"R9")
```

###  kickHandler.loadPlayerData = function(player: Player) 
**INTERNAL FUNCTION**

Loads player data on join. Not meant to be called by any module other than the playerAdded module. 