# InputOutput
Series of Outputs that are run once an input is recieved.
***
## Tutorial
1. Add a "InputOutput" to the scene
2. In the inspector, click the 'Add Output' button. This will create a new output that will be a child of the InputOutput node. You can add as many outputs as you need.
3. With an output selected, go to the signals tab and you will 2 signals at the top. The one we want to use is the output_triggered signal. Connect this to whatever method you want activated once this output is ran.
4. With an output selected, go to the signals tab and you will 2 signals at the top. The one we want to use is the output_triggered signal. Connect this to whatever method you want activated once this output is ran.
> You can run a specific output by adding an integer into the extra call arguments. By default, it will run all the outputs in order if an argument isn’t provided.
5. Adjust the timing and execution order of each Output by selecting the one you want to edit and editing the exported parameters in the inspector.
> 'Delay' determines how long the output should wait until it sends its signals.

> 'Delay Next Output' tells the InputOutput Node if it should wait for this Output to finish before going to next one. This feature only works if there is a delay and you are running all outputs in order, which you can review in Running InputOutput.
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
