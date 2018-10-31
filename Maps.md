# Maps
The game world is organized into maps and layers within maps. There is a static "landscape" layer that is created at the beginning of the game and is rarely altered during gameplay. In addition, there is an "entities" layer that is created at the beginning of the game and then refreshed upon user input. The "entities" layer is displayed above the "landscape" layer.

## Landscape
The landscape layer features hard collisions, accounting for walls and obstacles that cannot be walked on including desks, sinks, tables, and built-in appliances. 

## Entities
The entities layer features soft collisions and trigger zones for the purpose of entity interaction. The player can step on certain entities and interact with them or stand adjacent to a surface and interact with objects on the surface.

