## BPFL_MissionSystem
This blueprint function library contains methods for using Mission data tables and extracting their details.

### Create Random Mission
Given a list of possible zones, this will assign random numbers to a new FMission and output it.

### New Mission
Given a data table and threat level, find a random mission.

> **Input**
> - MissionTable - Data Table (Must use FMission struct or it could break)
> - ThreatLevel - Float

> **Output**
> - Mission - FMission, a struct with all the mission info

### Get Mission Details
Given an FMission struct, this will extract all information in a ready to use way. Meant to prevent having to write specific data extraction every time.

### Sanitize Mission Data
Given an FMission struct, this clamps the min/max variables and prevents the max from being smaller than the min. Used internally to try an prevent errors if data is invalid.

### Get Waypoint Spawns
Given an FMission, output the relevant data and choose a random amount of waypoints to spawn, using the min/max.

### TODO
- Function that determines adjacent zones.