# BooleanSwitch
Logic Gate that holds a boolean value (switch). This value determines what signal will be sent.
***
## Tutorial
![alt](https://github.com/LambdaPyro/Level-Design-Logic/blob/Asset-Library-Icon/bs_example.png)
1. Add a "BooleanSwitch" to the scene
2. Determine if "switch" should start true or false and set it accordingly in the inspector.
3. Connect a signal from another node to the BooleanSwitch. 
> To trigger the boolean_true_triggered and boolean_false_triggered signals, use: run_boolean_state(). 
> You can also change "switch" to a new state and immediately run the output via change_boolean_state()
4. Connect an emitting signal from the BooleanSwitch type to another node.
***

## Variables
`bool switch` Primary boolean used to determine what signal should be sent
***

## Signals and Functions
`signal boolean_true_triggered` Sent once the true state is triggered

`signal boolean_false_triggered` Sent once the false state is triggered

`func change_boolean_state(new_bool_state : bool = !switch, run_new_state : bool = false)` Changes the value of "switch" to a given state or the opposite of its current state

`func run_boolean_state` Run the BooleanSwitch and determine which signal to run based on "switch"