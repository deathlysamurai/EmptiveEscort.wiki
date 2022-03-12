## TODO:
* Re-examine the receiver interface function(s) for a mission based approach
* Refactor WaypointBase with mission based children and new approach in mind
* Adjust Radio to suit the above
* Implement any new signaling logic for mission progress and hud updating

***


### Current Waypoint Flow (03-11-22)
* WaypointRadio builds an array of all actors with WaypointReceivers attached, and checks for or spawns new Waypoints.
* When a waypoint is cleared, it signals Radio via the Receiver interface. Radio then signals the relevant actors and updates it's internal data as needed.
* When all waypoints are cleared, Radio creates new ones based on a spawn and zone variables.

### BP_WaypointBase
_Actor_

Can be hand placed in level. If there are no active waypoints in the level, all inactive waypoints are destroyed and new waypoints are randomly spawned across the map area. Applies a material for when it's "active" or "disabled".
Variables:
* Active: Boolean for if it is active (True) or not (False)
* ActiveMaterial: Material used when Active = True
* DisabledMaterial: Material used when Active = False
* Radio: object reference to the WaypointRadio that signals will be sent to

### BPI_WaypointReceiver
_Interface_

If an actor has this, they can receive info from the waypoints or Radio.
Current variables:
- WaypointBase Actor
- Active Boolean

### BP_WaypointRadio
_Actor_

The central message carrier for all active waypoints and receivers. Only one of these should be included in a level, and one is required for waypoints to function as intended.
Variables:
Private
- WaypointArray
- RadioListeners
- ActiveWaypointCount
Public
- Waypoint Spawn Limit - The number of waypoints that the Radio will attempt to spawn each round. It's an upper limit, as some waypoints might be destroyed depending on collision handling settings.
- ZoneArray - The set of zones that the Radio will pull from when deciding where to spawn waypoints.
- SingleZoneSpawn - "True" indicates that the waypoints should all spawn in the same zone each round. "False" will set the zone to be randomized between each individual waypoint spawn.
- CollisionHandlingOverride - Set what type of collision handling to use. For testing purposes, can be easily removed in future.