# Counter
Can add or subtract to an internal integer, and send that integer to other nodes. Has a minimum and maximum value for unique cases.
***
## Tutorial
1. Add a "Counter" to the scene
2. Set your desired settings for all of the variables in the inspector.
3. Connect a signal from another node to the Counter. Choose any of the public methods.
4. Connect an emitting signal from the Counter type to another node.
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