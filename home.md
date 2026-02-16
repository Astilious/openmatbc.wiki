# OpenMATB Collaborative Wiki

This wiki details usage of OpenMATB Collaborative (OpenMATBC). The basic 
process for using OpenMATBC in an experiment is:
1. Determine Scenario Features
2. Create a Scenario
3. Run the Experiment
4. Extract Experiment Results

These steps are detailed farther below. In addition, installation instructions
can be found [here](installation.md).

## Determine Scenario Features

MATB is a very flexible tool for providing a task load in experiments. This 
section gives some guidance on the most important ways you can configure 
OpenMATBC to suit your needs.

### Basic Structure

OpenMATBC is designed to function best when your experiment is divided into 
task blocks. The summary statistics produced by OpenMATBC will be easier to use
if each of your experimental conditions occurs in different blocks. A single
experiment condition could have several associated blocks, however. For example
condition A might be associated with blocks 1, 2 and 3, while condition B is
associated with blocks 4, 5 and 6.

It is possible to make use of OpenMATBC with experimental designs that do not
fit this structure, but you may need to write your own software to extract
relevant information from the raw OpenMATBC logs.

### Duration

OpenMATBC allows you to set any duration for each task block. Keep in mind, 
however, that some of the subtasks do not cleanly divide into shorter time 
periods. For example, the collaborative matching task has each scene last a set
duration, with one minute recommended. If you are using the scenario generator
and your task block's duration is not exactly divisible by the scene duration,
the collaborative matching task will not present any scene in the leftover time.

### Difficulty

If you are using the scenario generator you can set a difficulty value for each
of your task blocks. This value is between 0.0 and 1.0 and set separately for
each subtask. 0.0 is designed to be extremely easy, such that any participant 
that understands the subtask should be able achieve high performance on a
difficulty 0.0 subtask. 1.0 is designed to be extremely difficult, to ensure 
that even the most skilled participant will not be able to achieve high 
performance on a difficulty 1.0 subtask. Values between those two extremes are 
designed to interpolate between them in a roughly linear fashion.

If you are not using the scenario generator, you will need to create every event
that occurs during the experiment block yourself. Look at the detailed pages on
the individual [subtasks](subtasks.md) for more information on how to do this.

### Surveys

OpenMATBC allows you to present surveys to participants. It is suggested you
put surveys in their own blocks. Only likert scale surveys are supported at this
time. See the [survey](survey.md) page for more information.

### Instructions

OpenMATBC allows you to present instructions to participants. It is suggested 
you put instructions in their own blocks. Instructions can include both text and
images, can have minimum presentation duration after which participants press a 
button to move on. Instructions can be used for literal instructions, or to 
pause the task, either for breaks or other experimental manipulations. See the 
[instruction](instruction.md) page for more information.

## Create a Scenario

OpenMATBC can be used with or without the scenario generator, however, using
the scenario generator is recommended unless your experiment requires something
the scenario generator does not support. See the 
[scenario generator](scenario_generator.md) page for details on how to write a 
scenario for the scenario generator, as well as how to use the scenario 
generator.

If you are not using the scenario generator, you will need to create every event
that occurs during the experiment block yourself. Detailed instructions for this
are not provided by this wiki, however, you can look at the scenarios produced
by the scenario generator to get an idea of how to do this.

## Run the Experiment

Details on how to launch an experiment in OpenMATBC are available 
[here](running.md).

## Extract Experiment Results

OpenMATBC produces a log file for each run. These log files give every event
that occurred during the run. The log file format is not currently documented. 

The raw log files are somewhat human readable, but are too verbose to be easily
used for analysis. OpenMATBC provides a tool to produce summary statistics from
the raw log files. Details on how to use this tool are available 
[here](summary_statistics.md).
