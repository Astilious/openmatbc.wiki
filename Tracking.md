# Tracking Subtask

The tracking subtask involves keeping a moving cursor within a specified area 
using a joystick.

## Example Instructions

The following is an example of the instructions that can be given to
participants performing this subtask. These instructions were used effectively 
in past experiments:

You will see a circular cursor moving within a large square. Within the 
large square is a small box. Use your joystick to keep the circular indicator
within the small square.

![](images/tracking_annotated.jpg)

## Scenario Generator Configuration

A tracking subtask can be defined in a scenario generator block as a
`[[segments.tasks]]` entry with the following parameters:
- `name`: Must be `"tracking"`.
- `difficulty`: A float between 0.0 and 1.0, inclusive. Sets the difficulty 
  level at which the subtask is to be generated. 0.0 is the easiest difficulty, 
  1.0 is the hardest difficulty.
- `network`: Optional. Must be one of `"client"`, `"server"`, `"as_host"` or
  `"no"`. If `"client"` the subtask will be generated as a client subtask. If
  `"server"` the subtask will be generated as a server subtask. If `"as_host"` 
  the subtask will use the host's network configuration. If `"no"` the subtask 
  will not use the network. If not specified the subtask will use `"as_host"`.

## Collaborative Functionality

The tracking subtask can be used in a collaborative scenario. In this
case one participant's scenario should set `network` to `"server"` and the other
participant's scenario should set `network` to `"client"`, or simply use
`"as_host"` for both participants. This version of the subtask is identical to 
the single participant version, except that both participant's joystick inputs
can move the cursor, and the cursor position is shared. `difficulty` should be 
set to the same value for both participants.

This function has not been used in any experiments yet, so there may be 
undiscovered bugs. If you encounter any problems, please report them.

## Summary Statistics

Running the summary statistics tool on a log file with periods using the 
tracking subtask will produce the following summary statistics:
- `average_tracking_error`: The average offset of the cursor from the centre of
  the target area.
- `tracking_times_out_of_bounds`: A list of every time the cursor was outside
  the target area. Each entry is a tuple of the form `(start, end)`, where 
  `start` is the time the cursor first went out of bounds, and `end` is the time
  the cursor returned to the target area. All times are UTC nanoseconds since
  the epoch.
- `tracking_total_time_out_of_bounds`: The total time the cursor was outside the
  target area, given in nanoseconds.
- `tracking_score`: A score between 0 and 1 for the tracking task, with 0
  indicating complete failure and 1 indicating perfect performance. `1-(o/t)`, 
  where `o` is the time the cursor was outside the target area and `t` is the 
  total time in the period being analysed.