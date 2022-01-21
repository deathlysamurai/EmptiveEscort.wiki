# Escort
The object(s) that the player will need to protect. Can move on its own to waypoints. Opportunity for player support actions.

### EscortControllerBP
_AI Controller_

Available for future customization, nothing additional currently implemented

### EscortBP
_Paper Character_

Currently finds first waypoint in hierarchy and moves using Simple Move to Actor towards it

TODO:
* Ability to select the waypoint from all possible options (nearest, farthest, priority queue, etc)
* Health and taking damage
* Adjust collision rules to match with other objects (should overlap with waypoints, but hit other actors)

### WaypointBP
_Actor_

Currently is hand placed in the level. Applies a material for when it's "active" or "disabled"

TODO:
* Randomized placement (Optional)
* Hooks for UI/Game state to latch onto
* Further implement the disabled state