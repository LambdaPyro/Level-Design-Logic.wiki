# Randomizer
Creates a random integer between a minimum and maximum value.
***
## Tutorial
![alt](https://github.com/LambdaPyro/Level-Design-Logic/blob/Asset-Library-Icon/random_example.png)
1. Add a "Randomizer" to the scene
2. Go to the inspector and set your desired maximum and minimum numbers. This will determine the range of numbers the randomizer can generate.
3. Connect a signal from another node to the get_random_number() function.
4. Connect the random_num_generated signal from the Randomizer type to another node.
***
## Variables
`int max` maximum number that the randomizer can reach.

`int min` minimum number that the randomizer can reach.

***
## Signals and Functions
`signal random_num_generated(value: Variant)` Sends a random number in range

`func get_random_number()` generates a random number between the minimum and maximum number