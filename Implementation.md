Last edited: 2019-07-01

First of all I want to say that the program has been coded a little on the go and in its current version it is a bit messy, but I will try my best to explain how it works.

Currently the program is compound of the following scripts:
* **common.py**: As the name says, contains code and some global variables used by multiple files.
* **load_data.py**: Contains all functions related to load data.
* **matching.py**: Does all the things related to generate the template and saving it.
* **matching_frontend.py**: Handles the GUI and cl of the matching.
* **interface.py**: The existence of this file is questionable. Its purpose was to make the front end a little cleaner and to separate the frontend from the backend, to not have to modify both. But it only masks the matching.py and load_data.py, as simulation.py bypasses this file, it's a little messy. Now it has the additional purpose of handling the queues to communicate the GUI main thread with the threads that do the backend stuff. It has been implemented like that because the queues are a solution to communicate with the GUI and this scripts should not care about the GUI.
* **simulation.py**: Does the simulation computations and saves the results.
* **simulation_frontend.py**: Handles the GUI and cl of the simulation.
* **QMPrimers.py**: Contains the main function. Handles the main GUI than wraps the GUIs from matching_frontend.py and simulation_frontend.py.