* d(text) - debug string to console

* Sleep(miliseconds)

* IsInGame()

* GetStartupPath()

* GetDistance(x,y,z,x1,y1,z1)

* RegisterEventHandler(eventName, function)
 - GameLoop.Update - every frame in ame
 - Module.Initialize - on initializing script
 - OneTimeCall - one time call

* GetGameState() 

* GetZone() - returns zone id

* GetNearestEnemy() - returns nearest entity table

* GetNearestLootable() - returns object id 

* CharacterList(method) - returns entities as entity tables, given by method condition
 - aggro
 - noks
 - attackable
 - friendly
 - gatherable
 - lootable
 - los
 - player
 - npc
 - vendor
 - alive
 - dead
 - lowesthealth
 - highesthealth
 - nearest
 - mindistance=
 - maxdistance=
 - coords=
 - waypoint=
 - exclude_objectid=
 - include_objectid=
 - exclude_modelid=
 - include_modelid=
* GetLocalEntity() - return local entity table

* GetEntity(objectid) - returns entity table of given objectid

* GetAgentDanger(objectid) - how much aggro has objectid

* BlacklistAdd(modelid) - add modelid to blacklist

* CanUseSkill(skillid)

* Reload() - reloads lua


* Player class - contains player table as well
* * Move(x,y,z) - move

* * MoveTo(x,y,z) - move and wait till it reaches the point

* * MoveToMarker(id) - move to waypoint

* * UseSkill(skillid) - uses skill on current target

* * IsBuffActive(skillid) - is buff active

* * SetTarget(ObjectID) - sets current target

* * Attack(ObjectID) - attacks

* * Interact(ObjectID) - interacts with objectid e.g NPC

* * Gather(ObjectID) - gathers node

* * Loot(ObjectID) - autoloot

* * Los(ObjectID) - checks line of sight and collision between object 1=true 0=false -1=invalid id -2=no entity -3=no waypoints

* * Resurrect()

* * Rest(true/false) - resting

* * GetSkillCasttime(skillid)

* * GetTarget() - returns ObjectID of current target

Usage example:

`target = GetNearestEnemy().ObjectID`

`Player.Attack(target)`