# Interactable
Simple Input trigger for Level Design Logic. Intended for players to "interact" with scripted sequences
***
## Tutorial
![alt](https://github.com/LambdaPyro/Level-Design-Logic/blob/Asset-Library-Icon/interact_example.png)
1. Add an "Interactable" to the scene
2. In the inspector, click the 'Add Collider' button. This will create a new CollisionShape3D as a child of your Interactable. **Do not change the CollisionShape3D's shape to anything outside of BoxShape3D. The gizmo only recognizes that shape and will display incorrectly with other shapes.**
3. In the inspector, adjust the Interactable as needed. 
> If you want it to run once, make sure to check mark Run Once.

> If you want only want a specific object to communicate with the Interactable, enter a secret code in the inspector. This ensure that only objects that provide the correct string to the interactable can start the logic.
4. Connect another objects signal to the interact() function
5. Connect the interacted signal to another object.
***
## Variables
`bool run_once` Determines if the output should only run in order once

`String secret_code` Acts as secret_code, to see if an entity should interact with it. Good for seperating Player and NPC interactions. Good example would be having all NPCs emit and interaction signal with a string called "NPC." This would allow NPCs to have interactables that only accept their input.
***
## Signals and Functions
`signal interacted` Emitted once the object has been interacted with

`func interact(guess : String = secret_code)` Tells the Interactable that an entity has interacted with it