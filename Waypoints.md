### BP_WaypointBase
_Actor_

Can be hand placed in level. If there are no active waypoints in the level, all inactive waypoints are destroyed and new waypoints are randomly spawned across the map area. Applies a material for when it's "active" or "disabled".
Variables:
* Active: Boolean for if it is active (True) or not (False)
* ActiveMaterial: Material used when Active = True
* DisabledMaterial: Material used when Active = False
* Radio: object reference to the WaypointRadio that signals will be sent to

## BPI_WaypointReceiver
_Interface_

If an actor has this, they can receive info from the waypoints or radio.
Current variables:
- WaypointBase Actor
- Active Boolean

## Spawning