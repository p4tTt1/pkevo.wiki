## TL;DR
The tool is designed for command-line use only and works on both Linux and Windows.

Make sure you completed the [Installation](Installation) steps. Then you can run the tool with the predefined settings by executing (assuming you start your CLI in the project root folder):
```bash
# open a terminal window inside the project root folder 
$ cd pkevo
$ python pkevo.py
```
You will receive the most important results in the CLI directly, and you will find a folder called `/simulation_results` containing all relevant output of the simulation.

## Running the application
**Note**: For all listed commands, assume you've opened a CLI and are currently located under `/project_root_folder/pkevo`.

The app does not provide a graphical user interface, so execution is done via CLI by executing the `/pkevo/pkevo.py` file, the main entry point of the application. The tool is designed to work out-of-the-box, so you can just run it without having to bother with a specific parameter setup. Simply execute the command:
```bash 
$ python pkevo.py
```
However, in order to perform specific tasks (e.g. selecting a different fitness function or target polyketide), you will have to alter certain parameters. To adjust parameters, edit them in the provided `pkevo_config.py` file (located under `/pkevo/config`). For a full overview of all parameters, please refer to [Chapter 4 - Settings and Parameters](Settings). 

You may also provide additional arguments directly when executing the main script, which alter the behaviour of the application (such as disabling file generation for storing output results and instead requesting more verbose print messages for the CLI output). To view available options and their effects, run:
```bash 
$ python pkevo.py -h
```
Or again refer to [Chapter 4 - Settings and Parameters](Settings) for more details.

## Example usage
1. To test if the Grammatical Evolution works correctly (might be useful when running the application for the first time on your system):
```bash
# Use the `string_distance` fitness function and don't generate any result files
$ python pkevo.py -f StringDistance -nf
```
2. If you want to include a specific _Individual_ in your starting generation, which you previously defined in `/pkevo/config/pkevo_config.py`, use the `-si` option:
```bash
# Use the defined starting individual for simulation. Note: an invalid starting individual is ignored
$ python pkevo.py -si
```

## Viewing results
At the moment (PKevo version 0.3) all results of a simulation are by default stored inside the `/simulation_results` folder. Inside there, for each simulation a folder indicating date and time of the execution stores various information about the generated populations, used parameters for the GE simulation, the best individual found, as well as graphics of the polyketide molecule and some statistical graphs. The main results are also visible in the CLI directly. Using the `-v` (or `--verbose`) option when executing the app, will print additional information to the CLI (however it does not contain any additional output compared to the persistently stored result files).