# Scenario Generator

The scenario generator provided with OpenMATBC is a tool to streamline the 
process of creating scenarios appropriate for your experiments. The process of 
using the scenario generator is simple:
1. Create a scenario generator file.
2. Run the scenario generator.
3. [Run your experiment](running.md) using the generated scenario file. 

## Create a Scenario Generator File

Scenario generator files are TOML files containing the high level details of the
scenarios you want to generate. Each scenario generator TOML file is divided 
into a list of `[[segments]]`. Each `[[segments]]` entry is a block of time in 
the experiment. The `name` field is a unique identifier for the segment. The 
`duration` field is the length of the segment in seconds. Each segment should 
contain one or more `[[segments.tasks]]`. Each `[[segments.tasks]]` entry is an 
[instruction](instruction.md), [survey](scales.md), or [subtask](subtasks.md) to
be performed during the segment. See each of those pages for more information on
how to they are defined.

An example scenario generator file is shown below:

```toml
[[segments]]
name = "example_instructions_block"
duration = 0
[[segments.tasks]]
name = "instructions"
file = "example_instructions.txt"

[[segments]]
name = "example_easy_block"
duration = 600
[[segments.tasks]]
name = "sysmon"
difficulty = 0.0
[[segments.tasks]]
name = "resman"
difficulty = 0.0

[[segments]]
name = "example_hard_block"
duration = 600
[[segments.tasks]]
name = "sysmon"
difficulty = 1.0
[[segments.tasks]]
name = "resman"
difficulty = 1.0

[[segments]]
name = "example_survey_block"
duration = 0
[[segments.tasks]]
name = "scales"
file = "example_survey.txt"
```

This example would generate a 20 minute scenario, plus the time it takes to
complete the instructions and survey. The first segment simply displays the
instructions to the participant. The second segment is an easy segment where the
participant performs only the system monitoring and resource management 
subtasks. The third segment is a hard segment where the participant performs 
only the system monitoring and resource management subtasks. The fourth segment
gives the participant a survey to fill out.

## Run the Scenario Generator

The scenario generator is run from the command line. The command to run the
scenario generator from your OpenMATBC folder is:

```bash
python "Scenario Generator/scenario_generator.py" -c <scenario_generator_file> -o <output_file>
```

Where `<scenario_generator_file>` is the path to the scenario generator file you
want to use, and `<output_file>` is the path to the file you want the scenario
generator to write the generated scenario to. Optionally `-s <seed>` can be
specified to set the random seed used to generate the scenario. If `-s` is not
specified, the random seed will be 42.

## Scenario Generator Variables

Scenario generator files can contain variables that are replaced with values
when the scenario is generated. Variables can make it easier to test different 
scenario configurations, or even simplify the process of dynamically generating
needed scenarios during an experiment. Variables are included in scenario 
generator TOML files by writing `"&var_name"` in place of any value in the file. 
An example is given below:

```toml
[[segments]]
name = "example_instructions_block"
duration = 0
[[segments.tasks]]
name = "instructions"
file = "example_instructions.txt"

[[segments]]
name = "example_easy_block"
duration = "&block_duration"
[[segments.tasks]]
name = "sysmon"
difficulty = "&easy_difficulty"
[[segments.tasks]]
name = "resman"
difficulty = "&easy_difficulty"

[[segments]]
name = "example_hard_block"
duration = "&block_duration"
[[segments.tasks]]
name = "sysmon"
difficulty = "&hard_difficulty"
[[segments.tasks]]
name = "resman"
difficulty = "&hard_difficulty"

[[segments]]
name = "example_survey_block"
duration = 0
[[segments.tasks]]
name = "scales"
file = "example_survey.txt"
```

In this example the variable `block_duration` is used to set the duration of the
each of the experiment task blocks, and the variables `easy_difficulty` and
`hard_difficulty` are used to set the difficulty of the subtasks within those
blocks.

The values of the variables are set when the scenario generator is run. An 
example based on the above scenario generator file is given below:

```bash
python "Scenario Generator/scenario_generator.py" -c example_with_vars.toml -o new_scenario.txt -v block_duration=600 -v easy_difficulty=0.0 -v hard_difficulty=1.0
```

This command will generate a scenario file exactly the same as what would result
from the first example scenario generator file.

## Scenario Generator and Networking

The scenario generator will vary the details of the scenarios it generates based
on the network configuration specified in the `[[segments.tasks]]` entries. It
will generate the same set of events if the network configuration is set to 
`"no"`, `"as_host"`, or `"server"`, but will generate a complimentary set of
events if the network configuration is set to `"client"`. This is particularly
critical for Collaborative Matching subtasks, where the client and server must
share exactly one shared object type.