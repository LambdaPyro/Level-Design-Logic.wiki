# InputOutput
Series of Outputs that are run once an input is recieved.
***
## Tutorial

***
## Variables
`bool run_once` Determines if the output should only run in order once
***
## Signals and Functions
`signal input_triggered` Sent once get_input() has been triggered.

`signal output_triggered` Sent when an output is triggered (only works if get_input() runs an specific index of the outputs)

`signal outputs_triggered` Sent once all Outputs have been triggered.

`func get_input(output_index: int = -1)` Triggers the InputOutput to either run all outputs or a specific output.
If the output index is less than 0, run all outputs
