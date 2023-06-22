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
