# Controls

## Gesture `alyxlib/controls/gesture.lua`

**Provides a system for tracking simple hand poses and gestures.**

Gestures are added with a unique name and a [0-1] curl range for each finger, or nil if the finger shouldn't be taken into consideration.

```lua
Gesture:AddGesture("AllFingersNoThumb", 1, 1, 1, 1, 0)
```

Built-in gestures can be removed to lower a small amount of processing cost, however this might produce undesirable results for other mods using the same gesture script if you plan to use a system like Scalable Init.

```lua
Gesture:RemoveGestures({"OpenHand", "ClosedFist"})
```

Recommended usage for tracking gestures is to register a callback function with a given set of conditions:

```lua
Gesture:RegisterCallback("start", 1, "ThumbsUp", nil, function(gesture)
    ---@cast gesture GESTURE_CALLBACK
    print(("Player made %s gesture at %d"):format(gesture.name, gesture.time))
end)
```

Generic gesture functions exist for all other times:

```lua
local g = Gesture:GetGesture(Player.PrimaryHand)
if g.name == "ThumbsUp" then
    print("Player did thumbs up")
end

local g = Gesture:GetGestureRaw(Player.PrimaryHand)
if g.index > 0.5 then
    print("Player has index more than half extended")
end
```

## Haptics `alyxlib/controls/haptics.lua`

**Haptic sequences allow for more complex vibrations than the one-shot pulses that the base API provides.**

A HapticSequence is created with a total duration, vibration strength, and pulse interval. The following sequence lasts for 1 second and vibrates every 10th of a second at half strength. This theoretically pulses 10 times in total.

```lua
local hapticSeq = HapticSequence(1, 0.5, 0.1)
```

After creating the sequence we can fire it at any point. If the sequence is fired again before finishing it will cancel the currently running sequence and start again.

```lua
hapticSeq:Fire()
```

## Input `alyxlib/controls/input.lua`

**Simplifies the tracking of button presses/releases. This system will automatically start when the player spawns unless told not to before the player spawns.**

```lua
Input.AutoStart = false
```

If not using `vscripts/alyxlib/core.lua`, load this file at game start using the following line:
```lua
require "alyxlib.controls.input"
```

The system can be told to track all buttons or individual buttons for those who are performant conscious:

```lua
Input:TrackAllButtons()
Input:TrackButtons({7, 17})
```

Common usage is to register a callback function which will fire whenever the passed conditions are met. `press`/`release` can be individually registered, followed by which hand to check (or -1 for both), the digital button to check, number of presses (if `press` kind), and the function to call.

```lua
Input:RegisterCallback("press", 1, 7, 1, function(data)
    ---@cast data INPUT_PRESS_CALLBACK
    print(("Button %s pressed at %.2f on %s"):format(
        Input:GetButtonDescription(data.button),
        data.press_time,
        Input:GetHandName(data.hand)
    ))
end)
```

```lua
Input:RegisterCallback("release", -1, 17, nil, function(data)
    ---@cast data INPUT_RELEASE_CALLBACK
    if data.held_time >= 5 then
        print(("Button %s charged for %d seconds on %s"):format(
            Input:GetButtonDescription(data.button),
            data.held_time, 
            Input:GetHandName(data.hand)
        ))
    end
end)
```

Other general use functions exist for checking presses and are extended to the hand class for ease of use:

```lua
if Player.PrimaryHand:Pressed(3) then end
if Player.PrimaryHand:Released(3) then end
if Player.PrimaryHand:Button(3) then end
if Player.PrimaryHand:ButtonTime(3) >= 5 then end
```

# Data

## Color `alyxlib/data/color.lua`

```lua
-- Create a red color
local red = Color(255, 0, 0, 255)
-- Implicit 0 for blue and green, and 255 for alpha
red = Color(255)
-- Same implicit values for green
local green = Color(nil, 255)
   
-- Make the color 50% darker
green:SetHSL(nil, nil, green.lightness * 0.5)
```

## Inventory `alyxlib/data/inventory.lua`

**An inventory is a table where each key has an integer value assigned to it. When a value hits 0 the key is removed from the table.**
    
```lua
require "alyxlib.data.inventory"
```

```lua
-- Create an inventory with 2 initial keys.
local inv = Inventory({
    gun = 1,
    metal = 4
})

-- Remove 1 from metal
-- Prints "3"
print(inv:Remove("metal"))

-- Add 3 to gun
-- Prints "4"
print(inv:Add("gun", 3))

-- Get the highest value key
-- Prints "gun  4"
print(inv:Highest())

-- To loop over the items, reference queue.items directly
for key, value in pairs(inv.items) do
    print(key, value)
end

-- Or use the `pairs` helper function:
for key, value in inv:pairs() do
    print(key, value)
end
```

This class supports `storage` with `Storage.SaveInventory()`:

```lua
Storage:SaveInventory('inv', inv)
inv = Storage:LoadInventory('inv')
```

Inventories are also natively saved using `Storage.Save()` or if encountered in a table being saved.

## Queue `alyxlib/data/queue.lua`

**Adds queue behaviour for tables with #queue.items being the front of the queue.**

```lua
-- Create a queue with 3 initial values.
-- 3 is the front of the queue.
local queue = Queue(1, 2, 3)

-- Prints "3"
print(queue:Dequeue())

-- Get multiple values
local a,b = queue:Dequeue(2)

-- Prints "2   1"
print(a,b)

-- Queue any values
stack:Enqueue('a','b','c')

-- To loop over the items, reference queue.items directly:
for index, value in ipairs(queue.items) do
    print(index, value)
end

-- Or use the `pairs` helper function:
for index, value in queue:pairs() do
    print(index, value)
end
```

This class supports `storage` with `Storage.SaveQueue()`:

```lua
Storage:SaveQueue('queue', queue)
queue = Storage:LoadQueue('queue')
```

Queues are also natively saved using `Storage.Save()` or if encountered in a table being saved.

## Stack `alyxlib/data/stack.lua`

**Adds stack behaviour for tables with index 1 as the top of the stack.**

```lua
-- Create a stack with 3 initial values.
-- 1 is the top of the stack.
local stack = Stack(1, 2, 3)

-- Prints "1"
print(stack:Pop())

-- Pop multiple values
local a,b = stack:Pop(2)

-- Prints "2   3"
print(a,b)

-- Push any values
stack:Push('a','b','c')

-- To loop over the items, reference stack.items directly:
for index, value in ipairs(stack.items) do
    print(index, value)
end

-- Or use the `pairs` helper function:
for index, value in stack:pairs() do
    print(index, value)
end
```

This class supports `storage` with `Storage.SaveStack()`:

```lua
Storage:SaveStack('stack', stack)
stack = Storage:LoadStack('stack')
```

Stacks are also natively saved using `Storage.Save()` or if encountered in a table being saved.

***
# Debug

## Common

**Debug utility functions.**

## Controller

**Allows quick debugging of VR controllers.**

## NoVR

***
# Extensions

# Entities

**Extensions for the `Entities` class.**

## Entity

**Provides base entity extension methods.**

## NPC

Extension for NPC entities. Some functions are specific to only one entity class such as `npc_combine_s`, check the individual function descriptions.

## QAngle

Provides QAngle class extension methods.

