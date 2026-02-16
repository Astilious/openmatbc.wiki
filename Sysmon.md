# System Monitoring Subtask

The system monitoring subtask involves monitoring lights and gauges and
responding to any failures that occur on them.

## Example Instructions

The following is an example of the instructions that can be given to
participants performing this subtask. These instructions were used effectively 
in past experiments:

For this subtask you must respond as quickly as possible to problems with a set 
of gauges and lights. When a gauge goes high or low press the associated 
function key (F1, F2, F3 or F4) to fix the problem. When the green light turns 
off, press F5 to fix the problem. When the red light turns on, press F6 to fix 
the problem. In all cases if you take too long to respond, the problem is fixed 
automatically and recorded as a failure.

![](images/sysmon_annotated.jpg)

## Scenario Generator Configuration

A system monitoring subtask can be defined in a scenario generator block as a
`[[segments.tasks]]` entry with the following parameters:
- `name`: Must be `"sysmon"`.
- `difficulty`: A float between 0.0 and 1.0, inclusive. Sets the difficulty 
  level at which the subtask is to be generated. 0.0 is the easiest difficulty, 
  1.0 is the hardest difficulty.
- `network`: Optional. Must be one of `"client"`, `"server"`, `"as_host"` or
  `"no"`. If `"client"` the subtask will be generated as a client subtask. If
  `"server"` the subtask will be generated as a server subtask. If `"as_host"` 
  the subtask will use the host's network configuration. If `"no"` the subtask 
  will not use the network. If not specified the subtask will use `"as_host"`.

## Collaborative Functionality

The system monitoring subtask can be used in a collaborative scenario. In
this case one participant's scenario should set `network` to `"server"` and the
other participant's scenario should set `network` to `"client"`, or simply use
`"as_host"` for both participants. This version of the subtask is identical to 
the single participant version, except that either participant can be the one to 
respond to the light and gauge failures, with the state of the lights and gauges
being shared. `difficulty` should be set to the same value for both 
participants.

This function has not been used in any experiments yet, so there may be 
undiscovered bugs. If you encounter any problems, please report them.

## Summary Statistics

Running the summary statistics tool on a log file with periods using the system 
monitoring subtask will produce the following summary statistics:
- `sysmon_events`: The total number of system monitoring events (times either a 
  gauge or light went into the failure state, as defined by the scenario) that 
  occurred.
- `sysmon_hits`: The number of times the participant correctly responded to a 
  system monitoring event.
- `sysmon_misses`: The number of times the participant hit a system monitoring
  task associated key when the relevant gauge or light was not in the failure
  state.
- `sysmon_failures`: The number of times the participant failed to respond to a
  system monitoring event before the time out occurred.
- `sysmon_average_response_time`: The average time taken to respond to a system
  monitoring event, in nanoseconds. Failures are treated as taking the full time
  out period.
- `sysmon_score`: A score between 0 and 1 for the system monitoring task, with 0
  indicating complete failure and 1 indicating perfect performance. 
  `1-((m+f)/t)`, minimum 0, where `m` is the number of times the participant 
  pressed a button associated with a gauge or light that was not in a failure 
  state, `f` is the number of times the participant did not respond to a failure
  in time and `t` is the total number of failure events.