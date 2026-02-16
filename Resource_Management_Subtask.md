# Resource Management Subtask

The resource management subtask involves monitoring lights and gauges and
responding to any failures that occur on them.

## Example Instructions

The following is an example of the instructions that can be given to
participants performing this subtask. These instructions were used effectively 
in past experiments:

For this task you must manage the fuel levels of a set of tanks. The upper two 
tanks (A and B) are "Target Tanks" and must be maintained within the range 
indicated by the "Target Levels" bars on the sides of the tanks. Tanks E and F 
are "Infinite Tanks" that never change fuel level. Tanks C and D are "Any Level 
Tanks" that have finite fuel but no target level. To control the tank levels 
there are eight pumps connecting the tanks. Each pump has a number and may be 
turned on and off by pressing that number on the keyboard. Different pumps pump 
at different rates. Grey pumps are off, green pumps are on and red pumps have 
failed and cannot be used until they turn grey again. At regular intervals the 
tank levels and pumps will reset.

![](images/resman_annotated.jpg)

## Scenario Generator Configuration

A resource management subtask can be defined in a scenario generator block as a
`[[segments.tasks]]` entry with the following parameters:
- `name`: Must be `"resman"`.
- `difficulty`: A float between 0.0 and 1.0, inclusive. Sets the difficulty 
  level at which the subtask is to be generated. 0.0 is the easiest difficulty, 
  1.0 is the hardest difficulty.
- `network`: Optional. Must be one of `"client"`, `"server"`, `"as_host"` or
  `"no"`. If `"client"` the subtask will be generated as a client subtask. If
  `"server"` the subtask will be generated as a server subtask. If `"as_host"` 
  the subtask will use the host's network configuration. If `"no"` the task will
  not use the network. If not specified the subtask will use `"as_host"`.
- `reset_blocks`: Optional. An integer indicating the number of resource 
  management blocks after which the resource management subtask tank values will
  be reset. If the value is 0, the resource management subtask will not reset
  the tank values except between segments. The duration of a resource management
  subtask block depends on difficulty.

## Collaborative Functionality

The resource management subtask can be used in a collaborative scenario. 
In this case one participant's scenario should set `network` to `"server"` and 
the other participant's scenario should set `network` to `"client"`, or simply 
use `"as_host"` for both participants. This version of the subtask is identical  
to the single participant version, except that either participant can turn the 
pumps on and off and the tank levels being shared. `difficulty` should be set to
the same value for both participants.

This function has not been used in any experiments yet, so there may be 
undiscovered bugs. If you encounter any problems, please report them.

## Summary Statistics

Running the summary statistics tool on a log file with periods using the 
resource management subtask will produce the following summary statistics:
- `resman_times_out_of_range`: The time periods in which each of the target 
  tanks (A and B) were out of range. This is given as two lists of tuples, one
  for each tank. Each tuple is of the form `(start, end)`, where `start` is the
  time the tank first went out of range, and `end` is the time the tank returned
  to the target range. All times are UTC nanoseconds since the epoch.
- `resman_total_time_out_of_range`: The total time the target tanks were out of
  range, given in nanoseconds.
- `resman_score`: A score between 0 and 1 for the resource management task, with
  0 indicating complete failure and 1 indicating perfect performance. 
  `1-0.5(a+b)/t`, where `a` is the time tank A was out of range, `b` is the time
  tank B was out of range and `t` is the total time in the period being analysed.