## fetch Module Documentation

The `fetch` module is a Lua module that provides functionality to retrieve assets and configurations within the framework. It is designed to be accessible from both the server and client scripts, and it resides within the framework modules folder.

### Usage

You can require the fetch module from the code below:

   ```lua
   local fetch = require(game:GetService("ReplicatedStorage").replicatedFramework.modules.fetch)
   ```

### Methods

The `fetch` module provides the following methods:

#### fetch.fetchModule(name: string)
Finds the first child of the `replicatedFramework.modules` folder using the provided `name` and returns it.

```lua
local module = fetch.fetchModule("ModuleName")
if module then
    -- Do something with the module
else
    -- Module not found
end
```

#### fetch.fetchClientModule(name: string)
Finds the first child of the `clientFramework.modules` folder using the provided `name` and returns it. If accessed from the server, it will automatically output a warning and return `nil`.

```lua
local clientModule = fetch.fetchClientModule("ModuleName")
if clientModule then
    -- Do something with the client module
else
    -- Client module not found or accessed from the server
end
```

#### fetch.fetchServerModule(name: string)
Finds the first child of the `serverFramework.modules` folder using the provided `name` and returns it. If accessed from the client, it will automatically output a warning and return `nil`.

```lua
local serverModule = fetch.fetchServerModule("ModuleName")
if serverModule then
    -- Do something with the server module
else
    -- Server module not found or accessed from the client
end
```

#### fetch.fetchConstant(name: string)
Finds the first child of the `constants` folder using the provided `name` and returns it.

```lua
local constant = fetch.fetchConstant("ConstantName")
if constant then
    -- Do something with the constant
else
    -- Constant not found
end
```

#### fetch.fetchResource(resourceBin: string, subResource: string)
Finds the first folder within the `Resources` folder specified by `resourceBin`, and finds the child with the name `subResource`, returning it.

```lua
local resource = fetch.fetchResource("ResourceBinName", "SubResourceName")
if resource then
    -- Do something with the resource
else
    -- Resource not found
end
```

### Notes

- The module assumes the presence of certain containers and folders within the game structure, such as `replicatedFramework.modules`, `constants`, `resources`, `clientFramework`, and `serverFramework`. Make sure these containers and folders are set up correctly in your game.
- When using the `fetch.fetchClientModule` and `fetch.fetchServerModule` methods, the module will automatically output warnings if accessed from the incorrect context (client or server) and return `nil`.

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