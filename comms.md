# Communications Subtask

The system monitoring subtask involves monitoring lights and gauges and
responding to any failures that occur on them.

## Example Instructions

The following is an example of the instructions that can be given to
participants performing this subtask. These instructions were used effectively 
in past experiments:

Periodically you will hear verbal messages. Those messages will give a callsign,
a communications channel and a frequency, such as "CRL001 turn your COM1 radio 
to frequency 123.4". If the callsign stated is the same as the "Callsign" given 
in the communications problem display, you should change the channel specified 
to the frequency given. This is done using the arrow keys on the keyboard.

![](images/comms_annotated.jpg)

## Scenario Generator Configuration

A communications subtask can be defined in a scenario generator block as a
`[[segments.tasks]]` entry with the following parameters:
- `name`: Must be `"comms"`.
- `difficulty`: A float between 0.0 and 1.0, inclusive. Sets the difficulty 
  level at which the subtask is to be generated. 0.0 is the easiest difficulty, 
  1.0 is the hardest difficulty.
- `network`: Optional. Must be one of `"client"`, `"server"`, `"as_host"` or
  `"no"`. If `"client"` the subtask will be generated as a client subtask. If
  `"server"` the subtask will be generated as a server subtask. If `"as_host"` 
  the subtask will use the host's network configuration. If `"no"` the task will
  not use the network. If not specified the subtask will use `"as_host"`.

## Collaborative Functionality

The communications subtask can be used in a collaborative scenario. In
this case one participant's scenario should set `network` to `"server"` and the
other participant's scenario should set `network` to `"client"`, or simply use
`"as_host"` for both participants. This version of the subtask is identical to 
the single participant version, except that either participant can change the 
frequencies, and the frequency settings being shared. `difficulty` should be set
to the same value for both participants.

This function has not been used in any experiments yet, so there may be 
undiscovered bugs. If you encounter any problems, please report them.

## Summary Statistics

Running the summary statistics tool on a log file with periods using the 
communications subtask will produce the following summary statistics:
- `comms_responses`: Details of every communications subtask response given as
  the string produced by a python dictionary. The dictionary has the keys 
  `"timestamps"`, `"audio_dones"`, `"owns"`, `"channels"`, `"targets"` and 
  `"times_taken"`. `"timestamps"` contains a list of UTC nanoseconds since epoch
  timestamps for when each communications subtask event started. `"audio_dones"`
  contains a list of UTC nanoseconds since epoch timestamps for when the audio
  prompt for each communications subtask event finished playback. `"owns"` 
  contains whether each communications subtask event targeted the participant or
  was a distraction event. `"channels"` contains the channel for each
  communications subtask event. `"targets"` contains the target frequency for 
  each communications subtask event. `"times_taken"` contains the time taken for
  the participant to adjust the channel to the target frequency. `"count"` is 
  the total number of communications subtask callouts. `"own_count"` is the 
  total number of communications subtask callouts that should have been 
  responded to. `"failures"` is the total number of communications subtask 
 callouts that were not responded to correctly.
- `comms_average_response_time`: The average time taken to respond to a 
  communications subtask event, in nanoseconds. If the setting is not correct 
  one minute after the callout the response is considered a failure and the 
  time taken is treated as the full minute.
- `comms_score`: A score between 0 and 1 for the communications task, with 0
  indicating complete failure and 1 indicating perfect performance. The score is
  calculated as `1-(f/c)`, where `f` is the number of times the participant did 
  not respond to a call out that gave the participant's callsign quickly enough 
  and `c` is the number of call outs that gave the participant's callsign.