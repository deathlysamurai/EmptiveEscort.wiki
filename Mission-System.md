# Tools
## FMission
The struct that powers it all. Used in variables where you need a singular mission to be passed around or parsed. Used in Data Tables for making lists of possible missions.

> _Text_ - Mission Name, Mission Description  
> _EMission_ - MissionType  
> _Int_ - ArrayZones  
> _Int_ - WaypointMinimum, WaypointMaximum, Reward  
> _Float_ - ThreatLevelMinimum, ThreatLevelMaximum, ThreatGenerated

## [BPFL_MissionSystem](./Mission-System-Library)
The function library used for interacting with mission data tables and structs.

# Implementation
BP_WaypointRadio (Radio) is used as the main mission interaction actor, since it's responsible for spawning and managing waypoints and their updates. You can give the instance of Radio a data table or composite data table with struct FMission and it'll use that list for generating missions on the map.

Threat level is used as the difficulty gate. The higher the threat level, the harder/longer the missions.