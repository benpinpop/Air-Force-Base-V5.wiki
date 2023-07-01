# kickHandler Module Documentation

The `kickHandler` module is a top-level module that provides kick functions to back-end modules for removing exploiters or handling exceptions. It includes functionality to automatically ban a user from the game after being kicked three times. The kickHandler aims to minimize false positives; however, they are still possible. Any false kicks should be reported to a developer immediately, as they are recorded permanently and require developer code execution to modify.

After 3 kicks from the kickHandler, the player will be permanently banned.

## Error Code Documentation
**Codes that could potentially have false positives are indicated below with "FALSE POSITIVE POSSIBILITY."**

- R1: Not authorized to use the radio and attempting to send a message through remote.
- R2: Attempting to get a cache of a channel but not allowed to broadcast on any channels.
- R3: Attempting to set the callsign as blank or over 5 characters.
- R4: Attempting to bypass distress radio cooldown or (DEBUG: MESSAGE IS NIL AND ISDISTRESSMESSAGE IS NIL/FALSE) - **FALSE POSITIVE POSSIBILITY**

## KickHandler Falsely Bans a User

If a user needs their data cleared and the headquarters is certain that it is not a false ban, a developer should be directed to run the following code in the development console:

```lua
local playerUserId = INPUTUSERIDHERE
local DataStoreService = game:GetService("DataStoreService")
local kickDataStore = DataStoreService:GetDataStore("kickDataStore")
kickDataStore:RemoveAsync(playerUserId)
```

## Function Documentation

### kickHandler.kickUser(player: Player, errorCode: string)

Kicks the specified `player` from the game with the provided `errorCode` and logs it into a datastore.

**Usage:**

```lua
kickHandler.kickUser(game.Players.benpinpop, "R9")
```

### kickHandler.loadPlayerData(player: Player)
**INTERNAL FUNCTION**

Loads player data on join. This function is intended to be called internally by the playerAdded module and is not meant to be called by any other module.