
## toolHandler Module Documentation

The `toolHandler` module within the replicated framework with the intent of handling tool giving and fetching. 

### Usage

You can require the fetch module from the code below:


   ```lua
   local toolHandler = require(game:GetService("ReplicatedStorage").replicatedFramework.modules.toolHandler)
   ```

### Methods

The `toolHandler` module provides the following methods:

#### toolHandler.fetchTool(toolName: string)
Finds a tool with the provided `toolName` within the `storageFramework.tools` folder and returns it. If the tool is not found, it will output a warning.

```lua
local tool = toolHandler.fetchTool("ToolName")
if tool then
    -- Do something with the tool
else
    -- Tool not found
end
```

#### toolHandler.giveTool(player: Player, tool: string | Tool)
Gives the specified `tool` to the `player`. The `tool` can be either the name of the tool as a string or a reference to the tool itself. If the `tool` is a string, it will be fetched using the `fetchTool` method internally.

```lua
toolHandler.giveTool(player, "ToolName")
```
or
```lua
local tool = toolHandler.fetchTool("ToolName")
toolHandler.giveTool(player, tool)
```

#### toolHandler.doesPlayerHaveTool(player: Player, tool: string)
Checks if the `player` has the specified `tool` in their backpack or equipped to their character. Returns `true` if the player has the tool, `false` otherwise.

```lua
if toolHandler.doesPlayerHaveTool(player, "ToolName") then
    -- Player has the tool
else
    -- Player does not have the tool
end
```

#### toolHandler.giveToolOnCharacterSpawn(player: Player, tool: string | Tool)
Gives the specified `tool` to the `player` when their character spawns and automatically gives it again if the character is respawned. The `tool` can be either the name of the tool as a string or a reference to the tool itself. If the `tool` is a string, it will be fetched using the `fetchTool` method internally.

```lua
toolHandler.giveToolOnCharacterSpawn(player, "ToolName")
```
or
```lua
local tool = toolHandler.fetchTool("ToolName")
toolHandler.giveToolOnCharacterSpawn(player, tool)
```

### Notes

- When using the `giveTool` and `giveToolOnCharacterSpawn` methods, the module internally uses the `fetchTool` method to fetch the tool by name if it is provided as a string.
- The `doesPlayerHaveTool` method checks both the player's backpack and their character's equipped tools to determine if they have the specified tool.
- It is extremely recommended that you utilize this module from the **server**. While this module can be accessed from the client, it is essentially useless, as it cannot access serverside containers which contain tools. 