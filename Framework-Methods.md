# Framework Methods:

## SelectionBox:

_Methods are not case sensitive < strings >._

```lua
--Example:
PlantFramework.SelectionBox("fAdEiN", 1)
```

### Parameters

∎ Fade (In-Out)   < string >,< float >

[Param1: Fade the selection box in or out] 

[Param2: The animation's duration in seconds.]

### Selection box methods

```Lua
PlantFramework.SelectionBox("FadeIn", 3.5)

PlantFramework.SelectionBox("FadeOut", 3.5)
```

## Promptbutton:
### Parameters

∎ Prompt button < string >, < float >

[param1: The key that needs to be pressed] [param2: How long it should take to finish holding the button in seconds]

### Promptbutton Methods:

```lua
PlantFramework.PromptButton("E",2)
```

### Prompt button Events:

* Finished Event.

```lua
function FinishedEvent()

end

PlantFramework.PromptButton.FinishedPress:Connect(FinishedEvent)
```

## Water Effects:

### Parameters

∎ Start/Stop < string > < float >

[param1: function (start or stop)] [param2: effect duration]

```Lua
PlantFramework.WaterEffects("start", 3)
PlantFramework.WaterEffects("stop",3)
```

## Camera methods

### Parameters

∎ NewPosition/PlayerCamera < string >

[param1: Set the camera set to either a new position or the player camera]

```Lua
PlantFramework.Camera("NewPosition")
PlantFramework.Camera("PlayerCamera")
```

## Plant system

### Plant Methods


### Parameters

-----

PlantFramework.PlantSystem("GrowPlant")