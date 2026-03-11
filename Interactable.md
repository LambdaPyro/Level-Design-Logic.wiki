# Interactable
Simple Input trigger for Level Design Logic. Intended for players to "interact" with scripted sequences
***
## Tutorial
1. Add an "Interactable" to the scene
2. .
***
## Variables
`bool run_once` Determines if the output should only run in order once

`String secret_code` Acts as secret_code, to see if an entity should interact with it. Good for seperating Player and NPC interactions. Good example would be having all NPCs emit and interaction signal with a string called "NPC." This would allow NPCs to have interactables that only accept their input.
***
## Signals and Functions
`signal interacted` Emitted once the object has been interacted with

`func interact(guess : String = secret_code)` Tells the Interactable that an entity has interacted with it