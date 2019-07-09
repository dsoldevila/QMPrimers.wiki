# HOWTO

## HOWTO Open the program

**To execute the program in GUI mode just double click on it.**

If you are using the python script, type on a terminal:
```bash
python3.X QMPrimers
#where X depends on your python version
```
Go to the [next section](#howto-fast-guide) for a quick review of the program options.

**To execute the program in command line mode:**

If using the python script, type in a terminal:
```bash
python3.X QMPrimers --sim
```

If using the execuptable, type in a terminal:
```bash
./QMPrimers --sim
```
Go to the next section for a quick review of the program options. To display the help page of the simulaion, type:
```bash
QMPrimers --sim --help
```

## HOWTO Fast Guide
When the program opens, click on the simulation tab. Now you should have this on your screen:
![Matching Screenshot](https://github.com/dsoldevila/QMPrimers/blob/master/Misc/screenshot_sim.png)
  * The **template** entry is used to load the template file containing the matching results of the matching. The last matching template is automatically loaded, in that case "TEMPLATE FROM LAST MATCHING" will be writen in the template entry. See [Template File](#template-file) section for more info.
 * The **Output** entry (the second entry) is used to specify the path and name of the output file**s**. The program outputs 2 files: simout.csv, containing raw data and a text file simou.txt, containing basic statistics. For more info, see [Output Data](#output-data)
 * The **sample size** sets the number of random sequences to select at each step of the simulation.
 * The **Beta** parameter: The greater it is this constant the more expensive the mismatches will be on the amplification.
 * The **k** parameter is used to calculate the geometric proportion of each species. The greater the more unbalanced the proportions will be. Ranges from 0 to 1.
 * The **N** parameter sets the number of steps of the simulation.
 * The **Confidence Interval** is used when calculating the statistics.
 * **verbose**: If enabled the program will output warning messages such as a primer has been skipped because it has too few occurrences in the template, for example. An additional log file in the program root directory is also generated. This log file always prints the warnings. Activating the verbose options makes the program to log also messages with the info flag. 

## Template File
The template header can be obtained with the matching tab of this program or with any other, but at least the following data must be included. 
```txt
id,primerPair,fastaid,mismFT,mismRT
```
For more info, see [Output data](https://github.com/dsoldevila/QMPrimers/wiki/Matching#_positivecsv)

##Output
TODO
