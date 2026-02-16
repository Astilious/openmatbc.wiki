# Collaborative Matching Subtask

The collaborative matching subtask involves two participants communicating to
identify a common object in a scene and then keeping that object centred as the
scene moves.

## Example Instructions

The following is an example of the instructions that can be given to
participants performing this subtask. These instructions were used effectively 
in past experiments:

You will see a "window" into a scene. You can move this window around the scene 
using the joystick. This is analogous to flying a quadcopter drone while viewing
the scene directly below it.

In the scene you will see a variety of kinds of objects. Your partner will see a
similar scene, mostly containing different kinds of objects. There will be 
exactly one kind of object that appears in both of your scenes. You will need to
communicate with your partner to identify this object. Your goal is to navigate 
over this object and pull the trigger to select it. The selection box in the 
upper right shows your currently selected object. If both of you select the same
kind of object within the time limit you will move to the tracking phase, in 
which your drone's position will be randomly moved. Use the joystick to keep an 
object of the target type in the middle of the view. During the tracking phase
the selection box shows a red X if you are not on the correct object, otherwise
it shows the correct object.

![](images/collabmatch_annotated.jpg)

## Scenario Generator Configuration

A collaborative matching subtask can be defined in a scenario generator block as
a `[[segments.tasks]]` entry with the following parameters:
- `name`: Must be `"collabmatch"`.
- `difficulty`: A float between 0.0 and 1.0, inclusive. Sets the difficulty 
  level at which the subtask is to be generated. 0.0 is the easiest difficulty, 
  1.0 is the hardest difficulty. This value is only used if 
  `difficulty_matching` or `difficulty_post` are not specified, in which case
  this value is used in place of the unspecified values.
- `difficulty_matching`: Optional. A float between 0.0 and 1.0, inclusive. Sets
  the difficulty level at which the matching portion of the subtask is to be
  generated. 0.0 is the easiest difficulty, 1.0 is the hardest difficulty. If
  not specified the value of `difficulty` is used in place of the unspecified
  value.
- `difficulty_post`: Optional. A float between 0.0 and 1.0, inclusive. Sets
  the difficulty level at which the post-matching portion of the subtask is to
  be generated. 0.0 is the easiest difficulty, 1.0 is the hardest difficulty. If
  not specified the value of `difficulty` is used in place of the unspecified
  value.
- `network`: Must be one of `"client"` or `"server"`. If `"client"` the 
  subtask will be generated as a client task. If `"server"` the subtask will 
  be generated as a server subtask. `"as_host"` is not available as the 
  generator needs to know whether it's generating the client or server scene 
  (they must be complimentary to ensure they share exactly one object type).

## Collaborative Functionality

The collaborative matching subtask is a collaborative only subtask. One
participant's scenario should set `network` to `"server"` and the other 
participant's scenario should set `network` to `"client"`, or simply use
`"as_host"` for both participants.

## Summary Statistics

Running the summary statistics tool on a log file with periods using the 
collaborative matching subtask will produce the following summary statistics:
- `collabmatch_count`: The number of collaborative matching scenes that were 
  presented to the participants.
- `collabmatch_successes`: The number of times the participants successfully 
  selected the same object within the time limit.
- `collabmatch_failures`: The number of times the participants failed to select
  the same object within the time limit.
- `collabmatch_average_time`: The average time taken for the participants to 
  select the same object, in nanoseconds. Failures are treated as taking the 
  full time limit.
- `collabmatch_on_target_time`: The total time the participant kept the target
  object centred during the post-matching phase, in nanoseconds.
- `collabmatch_off_target_time`: The total time the participant did not keep the
  target object centred during the post-matching phase, in nanoseconds.
- `collabmatch_total_post_success_time`: The total time the participants spent
  in the post-matching phase after successfully selecting the same object, in
  nanoseconds.
- `collabmatch_total_time`: The total time the collaborative matching task was
  active, in nanoseconds.
- `collabmatch_score`: A score between 0 and 1 for the collaborative matching 
  task, with 0 indicating complete failure and 1 indicating perfect performance.
  `o/t`, where o is the total time spent over the target in the post-success 
  state and `t` is the total time in the period being analysed. 
- `collabmatch_matching_score`: A score between 0 and 1 for the matching phase
  of the collaborative matching task, with 0 indicating complete failure and 1
  indicating perfect performance. `1-(m/t)`, where `m` is the time spent in the 
  post-matching phase and `t` is the total time in the period being analysed.
- `collabmatch_post_success_score`: A score between 0 and 1 for the 
  post-matching phase of the collaborative matching task, with 0 indicating 
  complete failure and 1 indicating perfect performance. `o/t` where `o` is the 
  time spent over the target in the post-success state and `t` is the total time
  in the post success state.