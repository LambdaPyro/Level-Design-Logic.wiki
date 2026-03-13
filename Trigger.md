# Trigger
Area3D with better visualization, options to enable and disable types, and check if any node entering has the same name as a given string
***
## Tutorial
![alt](https://github.com/LambdaPyro/Level-Design-Logic/blob/Asset-Library-Icon/trigger_example.png)
1. Add a "Trigger" to the scene
2. In the inspector, click the 'Add Collider' button. This will create a new CollisionShape3D as a child of your Trigger. Adjust the size via the CollisionShape3D's handles. **Do not change the CollisionShape3D's shape to anything outside of BoxShape3D. The gizmo only recognizes that shape and will display incorrectly with other shapes.**
3. In the inspector, adjust the Trigger as needed. 
> If you want it to run once, make sure to check mark Run Once.

> If you want the Trigger to only interact with an area or body, adjust the Check Types as needed. This can also be adjusted via the set_check_types function.

> If you only want a specific object to communicate with the Trigger and you prefer not giving it a unique collision layer, enter a nodes name in the inspector via Specific Node. This ensures that only objects with that name can interact with the Trigger. _If not, you can leave this empty._ This can also be adjusted via the set_specific_node function.
4. Connect either of the Triggers enter or exit signals to another object.
> Make sure the proper type of the signal you chose is enabled in the inspector.
5. Connect the interacted signal to another object.
***
## Variables
`Variant check_types` Determines if the Trigger should check for either of the types below. 
> Area = 1 Body = 2

`bool run_once` Determines if the Trigger should only run once

`String specific_node` Compares a String to the name of any area or body that goes inside the Trigger. If it matches, it will emit the appropriate trigger. By default, the String is empty. This parameter is ignored when the string is empty.

***
## Signals and Functions
`signal trigger_area_entered` Emitted once an area enters the trigger

`signal trigger_area_exited` Emitted once an area exited the trigger

`signal trigger_body_entered` Emitted once a body enters the trigger

`signal trigger_body_exited` Emitted once a body exited the trigger

`func set_check_types(new_types: int)` Set new value for Check Types bitmask. Area = 1 Body = 2

`func set_specific_node(new_string: String)` Set new value for Specific Node string