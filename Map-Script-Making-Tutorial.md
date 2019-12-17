## Main Entry Function
The Main entry function in a script file is `WorldLoaded` function, you can put some initlization code here, such like get player and create objectives  
You may need some codes like this:
```
WorldLoaded = function()
    .....
end
```
## Create a objective
The objectives in game are some goals need player to finish, some objectives which fail will not effect the game play, but some objectives which fail will cause game over, if you want to create a objective, you can use the following code:
```

player = Player.GetPlayer("PLAYER NAME")
player.AddPrimaryObjective("Description String")   -[[Add a primary objective]]
player.AddSecondaryObjective("Description String")   -[[Add a secondary objective]]

```
An objective has three trigger, OnObjectiveAdded, OnObjectiveCompleted and OnObjectiveFailed  
`OnObjectiveAdded` will be triggered when call `AddPrimaryObjective` or `AddSecondaryObjective`  
`OnObjectiveCompleted` will be triggered when call `MarkCompletedObjective`  
`OnObjectiveFailed` will be triggered when call `MarkFailedObjective`  
Such like this:
```
ObjectiveObject = player.AddPrimaryObjective("blah")
player.MarkCompletedObjective(ObjectiveObject)
player.MarkFailedObjective(ObjectiveObject)


Trigger.OnObjectiveAdded = function(player, function(p, objectiveID))
    --[[ You can use p.GetObjectiveDescription(objectiveID) to get the objective description ]]
end

Trigger.OnObjectiveCompleted = function(player, function(p, objectiveID))
    --[[ You can use p.GetObjectiveDescription(objectiveID) to get the objective description ]]
end

Trigger.OnObjectiveFailed = function(player, function(p, objectiveID))
    --[[ You can use p.GetObjectiveDescription(objectiveID) to get the objective description ]]
end
```

When any primary objective failed, `OnPlayerLost` will be triggered, on the opposite, when all primary objectives are completed, `OnPlayerWon` will be triggered  
You can hook these two triggers yourself:
```
Trigger.OnPlayerLost = (player, LostFunction)  

Trigger.OnPlayerWon = (player, WonFunction)  
```

## Reference an actor
All actor defined in `map.yaml` can be referenced in map script file, for example, we have a `map.yaml` defined like this:  
```
MapFormat: 11
RequiresMod: example
Title: Placeholder
Author: BlahBlahBlah
Tileset: TILESET
MapSize: 100,200
Bounds: 2,5,96,188
Visibility: Lobby
Categories: Conquest
Players:
	PlayerReference@Neutral:
		Name: Neutral
		OwnsWorld: True
		NonCombatant: True
		Faction: Random
	PlayerReference@Creeps:
		Name: Creeps
		NonCombatant: True
		Faction: Random

Actors:
	Actor0: ACTOR_TYPE
		Location: 95,3
		Owner: Neutral
	Actor1: ACTOR_TYPE
		Location: 114,26
		Owner: Neutral
```  
If we want to reference `Actor0` in script file, such like we want to check its dead or not:  
```
if Actor0.IsDead then
    .....
end
```
We can write the actor's id defined in `map.yaml` directly in script file, and access all available properties of this actor.  
So, you can modify the actor id in `map.yaml` and make it more readable.  

## Tick Function
The tick function in script is a function which will be called by engine when engine update the game, so it means tick function will be called everytime  
So if you want to do something all the time, such like checking some actor's state, or sending forces over and over again, you can write your function in Tick function  
A `tick` function usually like this:  
```
Tick = function()
    ......
end
```

## OpenRA API
You can find full OpenRA Lua API here:  
https://github.com/OpenRA/OpenRA/wiki/Lua-API  

## Lua
### Assign a value:  
```
variable = 1
```  

### Condition
```
if condition-expression then
    ....
end
```

### Loop
```
while condition-expression do
    .....
end
```
or  
```
for x in arr do
    ....
end
```
or use openra version
```
Utils.Do(arr, function(element)
    ....
end)
```

### Comment
#### Single-line Comment
```
--[[This is a comment]]
```
#### Multi-line Comment
```
--[[
These are comments
--]]
```

### Array
```
arr = {"element1", "element2", "element3"}
```

### Table
```
tb = {}
tb["key"]="value"
```

### Access an element of an array
```
element  = arr[index]
```

### Define a function
```
FunctionName = function(Parameters)
   ....
end
```

### Call a function
```
FunctionName(Parameters)
```

### Return
```
return
```