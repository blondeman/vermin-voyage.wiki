## Mechanics

### Player

* The player will move around a 2d plane with a top down perspective using WASD or arrow keys
* The player can interact with objects by standing by them and clicking on them
* Interact-able objects will be highlighted
* When the player interacts with objects on the ship that require sight, the camera will zoom out
* The player should be able to seamlessly walk onto and off of the ship

### Ship Building

* The ship will be 2 dimensional, only one level
* Ship building tool will only create the frame and floor of the ship
* The ship builder will be controlled by nodes that are connected by lines
* Clicking on a node will let you choose to delete it, and dragging will move it
* Nodes cannot overlap, and lines cannot intersect, when violating this it should snap to the nearest valid point
* The ship will be symmetrical, with two center nodes
* Must have a minimum of 4 nodes
* Two types of nodes, side and center. Moving a side node will move its symmetrical counterpart

### Ship Objects

* Everything else on the ship will be placed by the player directly