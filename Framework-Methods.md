# Methods:

## SelectionBox:

_Methods are not case sensitive._

### Parameters:

∎ Fade (In-Out)   < string >,< float >

[Param1: Fade the selection box in or out] 

[Param2: How long the animation will take]

## Selection box methods

```Lua
PlantFramework.Selectionbox("FadeIn", 3.5)

PlantFramework.SelectionBox("FadeOut", 3.5)
```

### PromptButton:

Properties:

∎ Fade (In-Out)   < string >,< float >

## Promptbutton Methods:

```lua
PlantFramework.PromptButton("E",2)
```

## Promptbuttom Events:

* Finished Event.

```lua
function FinishedEvent()

end

PlantFramework.PromptButton.FinishedPress:Connect(FinishedEvent)
```

### Water Effects:

## Parameters

∎ Start < string > < float >

[param1: function (start or stop)] [param2: effect duration]

```Lua
PlantFramework.WaterEffects("start", 3)
PlantFramework.WaterEffects("stop",3)
```

### Camera methods