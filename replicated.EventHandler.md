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

