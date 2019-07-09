First of all I want to say that the program has been coded a little on the go and in its current version it is a bit messy, but I will try my best to explain how it works.

## Program structure schematic
![Program Structure](https://github.com/dsoldevila/QMPrimers/blob/master/Misc/program_structure.jpg)

## Explanation
Currently the program is compound of the following scripts:
* **common.py**: As the name says, contains code and some global variables used by multiple files.
* **load_data.py**: Contains all functions related to load data.
* **matching.py**: Does all the things related to generate the template and saving it.
* **matching_frontend.py**: Handles the GUI and cl of the matching.
* **interface.py**: The existence of this file is questionable. Its purpose was to make the front end a little cleaner and to separate the frontend from the backend, to not have to modify both. But it only masks the matching.py and load_data.py, as simulation.py bypasses this file, it's a little messy. It handles exceptions, but lately I've been moving the exception handlers to matching.py and load_data.py.
* **simulation.py**: Does the simulation computations and saves the results.
* **simulation_frontend.py**: Handles the GUI and cl of the simulation.
* **QMPrimers.py**: Contains the main function. Handles the main GUI than wraps the GUIs from matching_frontend.py and simulation_frontend.py.

Let's explain the flow of the program:
When QMPrimers.py is executed it checks the parameters passed to it.
* If there are none, creates an instance of the main GUI.
The main GUI then embeds an instance of the matching and simulate GUIs (located in matching_frontend.py and simulation_frontend.py) in form of tabs and, below them, a terminal. Finally it redirects the stdout to this embedded terminal and initializes the logging module. The GUIs are partially automated, they use the info

* If there are, initialized the logging module and then calls matching_cl() or sim_cl() (located in matching_frontend.py and simulation_frontend.py) depending on the parameters passed.


# TODO or delete
Let's see the scripts in more detail:

## common.py
### Global variables:
* DNA aplhabet (IUPAC Ambiguous DNA)
* The header of the template (a pandas table containing the results computed by matching.py)
* A score table that tells the algorithm whether 2 nucleotides match or don't.

### Classes:
* **PrimerPair**: Basically a struct containing the data of a particular primer pair.
* **Alignment**: Originally it's the results of the matching were stored in a chained list of alignments. Now the data is stored in a pandas Dataframe (a table) and what alignment does is to generate the "cooked" data from the raw data given by the matching. Specifically, from the position of the matching and the number of mismatches, it generates the mismatches location, type and base as well as some statistics

### functions
There are some functions related to the logger, to initialize  and to close it, as well as to select the verbosity level.


## load_data.py
The purpose of this file is to:
* Load the primer pairs file
* Load the genome file
* Check that the primer sequences are valid
* Remove invalid genome sequences
* Load a previously computed template
* Restore an incomplete template

## matching.py
Includes all the functions to compute the matching as well as other functions to store the results. 
It also features a function to recalculate the template to only take into account the n-end. mismatches.

## matching_frontend.py
### Global variables
* **parameters**: A table containing parameters of the matching. Adding a new parameter will made it appear on the GUI and will made it also understandable to the command line parser.

### GUI mode
* **GUI_matching**: It generates the matching tab. It's possible that it handles more stuff than it should, I'm not an expert in GUI programming, I will appreciate any advice :)

### Command line mode
* **matching_cl**: In command line mode, it parses the matching parameters and controls the flow of the program.

## interface.py
This file was made to make the front end a little cleaner and to separate the front end from the backend, to not have to modify both command line mode and gui mode when making changes on the back end. Now that the project is almost complete, maybe this file has no sense anymore. Especially if we take into account that the simulation backend bypasses this file.

## simulation.py
Contains the class Simulation, which compute the simulation and saves the files.

## simulation_frontend.py
### Global variables
* **parameters**: A table containing parameters of the matching. Adding a new parameter will made it appear on the GUI and will made it also understandable to the command line parser.

### GUI mode
* **GUI_simulate**: It generates the simulation tab.

### Command line mode
* **sim_cl**: In command line mode, it parses the simulation parameters and controls the flow of the program.

## QMPrimers
Contains the main function. It parses the first parameter:
* If there are none, it generates the main GUI and calls the matching and simulation GUIs
* If it finds "--match" or "--sim" it calls the corresponding command line mode function.

It also handles the logger and redirects stdout to the embedded terminal of the GUI.

