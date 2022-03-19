TODO:
- Map size and adjustments need to be reformatted into variables
- Add a way to set consistent variables (e.g. all widgets needing map size for math get the same size) on different maps, and for the map widgets to fetch them
- Custom rendering of map texture

## Map functionality
### Large Map
Toggled via "Tab" key or "Up" on D-pad. It hides the minimap while displayed.

Notes:
- Level must be centered on x = 0, y = 0

### Minimap
Notes:
- Static POIs will persist at edge of minimap

## Blueprints
### PointOfInterest Component
_Actor Component_
- Static - Boolean for if you want the POI to stay visible even when out of range of the minimap
- CustomImage - 2D Texture for use to customize the icon. Will be a throbber if no image is found.


POI = Point of Interest