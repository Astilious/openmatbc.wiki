# Instruction

The instruction system provides a method to give participants a survey during an
experiment. Instruction displays can include a combination of text and images. 
Instructions are always presented on their own, so participants cannot
simultaneously be presented with instructions and perform subtasks. Instructions
can have minimum presentation duration after which participants press a button 
to move on. Instructions can be used for literal instructions, or to pause the 
task, either for breaks or other experimental manipulations.

## Creating Instructions

Instructions are defined in the `Instructions` folder as a simple text file. 
Each file can contain comments (lines starting with `#`), and text in HTML 
format.

## Scenario Generator Configuration

An instruction block can be defined in a scenario generator block as a 
`[[segments.tasks]]` entry with the following parameters:
- `name`: Must be `"instructions"`.
- `file`: The name of the instructions file to use. This file must be in the 
  `Instructions` folder and be structured as specified above.
- `image`: Optional. The name of an image file to display with the instructions. 
  This file must be in the `Images` folder.
- `min_duration`: Optional. The minimum duration the instructions will be 
  displayed, in seconds. The participant will not be provided with a button to
  move on until this duration has passed. If not specified, the button is 
  available immediately.
