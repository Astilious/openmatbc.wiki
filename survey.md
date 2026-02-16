# Survey

The survey system provides a method to give participants a survey during an
experiment. Currently surveys can only be presented as a one or more Likert 
scales. Surveys are always presented on their own, so participants cannot
simultaneously complete a survey and perform subtasks.

## Creating a Survey

Surveys are defined in the `Scales` folder as a simple text file. Each file can
contain comments (lines starting with `#`), and one or more scales. Each Likert 
scale is defined as a single line in the following format:
`name;question;minimum_name/maximum_name;minimum_value/maximum_value/default_value`.
`name` is the internal name of the Likert scale, which will appear in the log 
and the summary statistics. `question` is the text of the question to be asked,
which will appear to the participant. `minimum_name` and `maximum_name` are the
text that will appear at the ends of the Likert scale, such as "Low" and "High".
`minimum_value` and `maximum_value` are integers giving the value to record when
the participant selects the minimum and maximum values, respectively. There will
be ticks between these values for every integer between them, `(maximum_value -
minimum_value) + 1` ticks in total. `default_value` is the value the slider on 
the Likert scale will start at.

## Scenario Generator Configuration

A survey block can be defined in a scenario generator block as a 
`[[segments.tasks]]` entry with the following parameters:
- `name`: Must be `"scales"`.
- `file`: The name of the survey file to use. This file must be in the `Scales`
  folder and be structured as specified above.

## Summary Statistics

Running the summary statistics tool on a log file with periods using the survey
subtask will produce a single entry for each Likert scale in the survey. The
entry will be the name of the scale, and the value will be the value selected by
the participant.