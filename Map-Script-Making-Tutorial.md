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
    --[[ You can use p.GetObjectiveDescription(objectiveID) to get the objective description_ ]]
end
```

When any primary objective failed, `OnPlayerLost` will be triggered, on the opposite, when all primary objectives are completed, `OnPlayerWon` will be triggered
You can trigger these two triggers yourself:
```
Trigger.OnPlayerLost = (player, LostFunction)  

Trigger.OnPlayerWon = (player, WonFunction)  
```