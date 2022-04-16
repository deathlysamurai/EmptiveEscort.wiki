## BP_WaypointRadio
_Actor_

The central message carrier for all active waypoints and receivers. Only one of these should be included in a level, and one is required for waypoints to function as intended.

Functions:
> Radio
> - 
> - 
> - 
> 
> Mission
> - 
> - 
> - 
> 
> Waypoint
> - 
> - 
> - 

Variables:
> Radio
> - WaypointArray - All waypoints used for the current mission. When they update their status, it will be pinged out to all listeners.
> - RadioListeners - Array of all actors with "BPI_WaypointReceiver" implemented, built at BeginPlay. Actors can opt in later by calling "TuneIn" function.
> - ActiveWaypointCount
>
> Mission
> - MissionTables - *Public* A data table of FMission structs that contain all missions this Radio will use.
> - CurrentMission - An FMission struct of the current mission that the Radio is using to spawn waypoints.
> - Phase - An enum of EPhase that is used to announce the game state.
>
> Other
> - ReturnLocation - *Public* A vector set to the location where you want the escort to return to between missions.
> - ZoneMap - The set of zones that the Radio will pull from when deciding where to spawn waypoints. Index is an integer. This is built at BeginPlay

TODO:
- Optimization: Have all actors tune in, with booleans for what types of updates they want to receive. Build separate arrays for each. Theory: One less "get all actors" call, fewer "for" loops

### BP_Waypoint
_Actor_

Placed by the Radio based on mission parameters. Applies a material for when it's "active" or "disabled".

Variables:
> * Active: Boolean for if it is active (True) or not (False)
> * ActiveMaterial: Material used when Active = True
> * DisabledMaterial: Material used when Active = False
> * Radio: object reference to the WaypointRadio that signals will be sent to

### BPI_WaypointReceiver
_Interface_

If an actor has this, they can receive info from the waypoints or Radio.

Functions:
> Ping Waypoint Status - Called when a waypoint changes status.
> - WaypointBase Actor
> - Active Boolean
>
> Ping Phase - Called when updating the current phase
> - Phase