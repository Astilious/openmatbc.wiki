# Running Experiments

Once you have [created a scenario](scenario_generator.md) you can run it as an
experiment. The process for this is relatively simple. Just run the command:

```bash
python "OpenMATB.py" <scenario_file_name>
```

Where `<scenario_file_name>` is the name of the scenario file you want to run. 
If you want to run the scenario with this machine acting as the server, instead
run the command:

```bash
python "OpenMATB.py" <scenario_file_name> -s -p=<port>
```

Where `<port>` is the port you want the server to listen on. If you want to run
the scenario with this machine acting as a client, instead run the command:

```bash
python "OpenMATB.py" <scenario_file_name> -c -p=<port> -h=<server_ip>
```

Where `<server_ip>` is the IP address of the server, and `<port>` is the port
the server is listening on.

If a scenario file name is not given but `-c` is specified, OpenMATBC will
ask the server for the scenario file name and use that. Note that this does not
transfer the whole file, just the file name, so a scenario file with the same 
name must be present on the client machine.

## Running Networked Experiment Example

To run a networked experiment, you will need two machines. One will act as the
server, and the other will act as the client. It is also possible to run both 
client and server on the same machine for testing purposes, however, only one
interface can be used at a time so this cannot be done for experiments.

Here is a step-by-step guide to running creating and running a very simple 
networked experiment:

1. Create a scenario generator scenario and duplicate it on the two machines. 
   For each task in the scenario specify `network = "&networking`. A simple 
   single segment example is:

   ```toml
   [[segments]]
   name = "example_easy_block"
   duration = 600
   [[segments.tasks]]
   name = "collabmatch"
   difficulty = 0.0
   network = "&networking"
   [[segments.tasks]]
   name = "resman"
   difficulty = 0.0
   reset_blocks = 1
   network = "&networking"
   ```

2. Copy the TOML file to both machines `OpenMATBC/Scenario Generation` 
   directory.

3. Run the scenario generator on both machines with the command:

   ```bash
   python "Scenario Generator/scenario_generator.py" -c "Scenario Generation\<scenario_gen>.toml" -o "Scenarios\<new_scenario>.txt" -v networking=client
   ```

   On the client machine, and:

   ```bash
   python "Scenario Generator/scenario_generator.py" -c "Scenario Generation\<scenario_gen>.toml" -o "Scenarios\<new_scenario>.txt" -v networking=server
   ```

   On the server machine, where `<scenario_gen>.toml` is the name of the 
   scenario generator file and `<new_scenario>.txt` is the name you wish the
   generated scenario to be saved as.

4. Run the server on the server machine with the command:

   ```bash
   python "OpenMATB.py" new_scenario.txt -s -p=<port>
   ```

   Where `<port>` is the port you want the server to listen on.

5. Run the client on the client machine with the command:

   ```bash
   python "OpenMATB.py" new_scenario.txt -c -p=<port> -h=<server_ip>
   ```

   Where `<server_ip>` is the IP address of the server, and `<port>` is the port
   the server is listening on.