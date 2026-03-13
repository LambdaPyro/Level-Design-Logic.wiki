# Counter
Can add or subtract to an internal integer, and send that integer to other nodes. Has a minimum and maximum value for unique cases.
***
## Tutorial
![alt](https://github.com/LambdaPyro/Level-Design-Logic/blob/Asset-Library-Icon/counter_example.png)
1. Add a "Counter" to the scene
2. Go to the inspector and set the initial value for Count. This is the number the counter will be checking.
3. Adjust the step variable to determine the increment of how much should be added or subtracted from the count.
4. Set your desired maximum and minimum numbers. This will determine an acceptable range of numbers the "Count" can go be in before triggering its Out of Range logic.
5. Select one of the four options in the Out of Range drop down. This determines what should happen if count is outside of the minimum and maximum range.
6. Connect a signal from another node to any of the public functions found in the Counter.
7. Connect a desired signal from the Counter type to another node.
***

## Variables
`int count` Current number of the counter

`int max` maximum number that the counter can reach

`int min` minimum number that the counter can reach

`int step` Increment size for each addition and subtraction

`reset_states out_of_range` Determines how a number should be handled when
> DISABLED = 0
> RESET_TO_CLOSEST = 1
> RESET_TO_MIN = 2
> RESET_TO_MAX = 3

***

## Signals and Functions
`signal maximum_reached` Emitted when the maximum number has been reached

`signal maximum_reached` Emitted when the minimum number has been reached

`signal number_updated` Emitted when the count is updated. Ensure you are sending count emitting, as methods will be looking for an integer

`func add(num: int = step)` Add a given number to the counters count

`func reset(setting: reset_states = out_of_range)` Resets the number to a given setting. Good for forcing max and min values

`func subtract(num: int = step)` Subtract a given number to the counters count