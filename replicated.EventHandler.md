## eventHandler Module Documentation

The `eventHandler` module is responsible for handling events within the replicated framework.

### Usage

To use the `eventHandler` module, require it in your code using the following Lua snippet:

```lua
local eventHandler = require(game:GetService("ReplicatedStorage").replicatedFramework.modules.EventHandler)
```

### Methods

The `eventHandler` module provides the following methods:

#### eventHandler.spawnEvent(eventType: string, eventName: string)
Creates a new event of the specified `eventType` with the given `eventName` and adds it to the `replicatedFramework.events` folder. Returns an initialized `Event` object for the created event.

```lua
local newEvent = eventHandler.spawnEvent("RemoteEvent", "EventName")
```

#### eventHandler.fetchEvent(eventName: string)
Finds and returns the event with the specified `eventName` from the `replicatedFramework.events` folder as an initialized `Event` object.

```lua
local event = eventHandler.fetchEvent("EventName")
if event then
    -- Do something with the event
else
    -- Event not found
end
```

#### eventHandler.isEventType(stringInput: string)
This method is internal and provides no utility other than to the module itself in checking if the input string is a valid event type. You should have no use for this. 

```lua
if eventHandler.isEventType("RemoteEvent") then
    -- Valid event type
else
    -- Invalid event type
end
```

## Event Class

The `Event` module in a sense is an overarching class that covers all types of events. In comparison to how BasePart is the base class to MeshParts, Parts, etc, the Event class provides basic utility and standardization for all events except for RemoteFunctions. 

### Usage

An object of the event class is created through the eventHandler, which documentation is provided for above. 

### Methods

The `Event` module provides the following methods:

#### Event:Fire(...)
Fires the event with the specified arguments (any). The behavior depends on whether the code is running on the server or the client. Returns the result if it is a `RemoteFunction` invocation.

```lua
event:Fire(...)
```

#### Event:FireAllClients(...)
Fires the event for all connected clients with the specified arguments (any). This method can only be used on the server.

```lua
event:FireAllClients(...)
```

#### Event:Wait()
Waits for the event to be fired. ([This is the same as doing Object.Event:Wait()](https://create.roblox.com/docs/reference/engine/datatypes/RBXScriptSignal#Wait)) This method is only available for `RemoteEvent` and `BindableEvent` types. If called on a `RemoteFunction`, it will display a warning message.

```lua
event:Wait()
```

#### Event:OnEvent(Callback: function)
Sets up a callback function to be executed when the event is fired. The callback function receives the event arguments. The `OnEvent` method of the `Event` module automatically disconnects any previously set callback function before setting up a new one.

```lua
event:OnEvent(function(...)
    -- Callback function code
end)
```

#### Event:Disconnect()
Disconnects the previously set callback function from the event. It stops listening to the event.

```lua
event:Disconnect()
```

### Notes
- Each `Event` object can have only one active callback function at a time. Setting up multiple callback functions on the same `Event` object will result in the previous ones being disconnected and replaced by the latest one.
- To listen for multiple events simultaneously, create separate `Event` objects for each event you want to handle and set up distinct callback functions for each object.

