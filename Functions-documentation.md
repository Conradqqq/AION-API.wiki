* d(text) - debug string to console
* Sleep(miliseconds)

* GetNearestEnemy() - returns nearest entity table


* GetLocalEntity() - return local player table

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

* * GetGlobals() - returns Entity table of player

* * GetSkillCasttime(skillid)

* * GetTarget() - returns ObjectID of current target

