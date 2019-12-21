## Pathfinder
### Published Topics
* `/path` (nav_msgs.msg.Path): The path from the camera/robot to the established pathfinding target. The target can be inferred by inspecting the Path object for the last one in the chain.
### Services
* `pathfinder_target`: Takes a Point(x,y,z) and sets it as the new pathfinding target. This triggers a new path search, which will be published to the `/path` topic.
* `find_path`: Trigger service initiates a path search, the resulting path from which will be published to the topic.