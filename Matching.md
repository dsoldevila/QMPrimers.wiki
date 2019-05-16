# HOWTO
## Howto: Graphical Interface Mode
To execute the program in GUI mode just type on a terminal:
```bash
python3.X QMPrimers
#where X depends on your python version
```

Now you should have this on your screen:
![Matching Screenshot](https://github.com/dsoldevila/QMPrimers/blob/master/Misc/screenshot_compute.png)
  * The **Genome** entry is used to load the fasta file.

  * The **Primer Pairs** entry is used to load the primer pairs file, with the format specified on [primer pairs file format](#primer-pairs-file).

  * The **Output** entry is used to specify the path and name of the output file**s**. The program outputs 2 csv files (output_positive.csv and output_negative.csv) and a text file (output_stats.txt) containing basic statistics. For more info, see [Output Data](#output-data)

  * The **Precomputed Template** entry is used to load a previous output file in order to bypass the computing. It's possible to load a template created by another program, but, obviously, the [same format must be followed.](#template-file) The program doesn't need all the output info to restore the template. When opened the Parameters section becomes hidden.

  * **Hanging primers**: mf = forward maximum missmatches, mr = reverse max. miss. 
    Primer pairs are allowed to match between [0-mf,len(genome)+mr] instead of just between the length of the genome

  * **Check integrity** is used to check if the genome file is correctly formated. The primer pairs file is always checked due to the fact that is expected to be a small file.

  * **The Output info** checklist is used to select which information the user wants to output to the output_positive.csv file.

  * **Nend miss.** outputs the number of missmatches in the N end and first nucleotides of the F and R primer respectively.

## Howto: Command Line Mode
Type:
```bash
python3.X QMPrimers --help
```
:)

# DATA FORMAT

## Genome File
The genome file must follow the fasta format.

## Primer Pairs File
The primer pairs file must have the following header. The order does not matter: 
```txt
id;forwardPrimer;fPDNA;reversePrimer;rPDNA;ampliconMinLength;ampiconMaxLength
```

## Template File
Raw header:
```txt
id,primerPair,fastaid,primerF,primerR,mismFT,mismRT,amplicon,F_pos,mismFT_loc,mismFT_type,mismFT_base,R_pos,mismRT_loc,mismRT_type,mismRT_base,mismFNn, mismRNn
```
For more info, see [Output data](#output-data) -> *_positive.csv

## Output Data
### *_positive.csv
This csv table contains all the matches that has found during the matching. The information that is saved is:
* **id**: A number that identifies unequivocally each match in the table. That's because it's possible to find multiple entries for the same genome and primer pair. 
* **primerPair**: Primer Pair identifier. 
* **fastaid**: Genome identifier.
* **primerF**: Identifier of the forward primer.
* **primerR**: Identifier of the reverse primer.
* **mism<F/N>T**: Number of missmatches on the Forward/Reverse primer.
* **amplicon**: Distance between the forward and the reverse primer.
* **<F/N>_pos**: Position of the Forward/Reverse primer on the genome.
* **mism<F/N>T_loc**: Location of the missmatches on the Forward/Reverse primer. **On the forward goes right to left. On both starts at 1.**
* **mism<F/N>T_type**: Nucleotides that produced each missmatch. 
* **mism<F/N>T_base**: Base of the nucleotides that produced each missmatch. 
* **mismNn**: Number of missmatches that occur on the n right nucleotides of the forward and the n left ones of the reverse. Only displayed if "Nend miss." in Output Info is set.

Here we can see an example followed by a descriptive image of the explained above:
![Output Example](https://github.com/dsoldevila/QMPrimers/blob/master/Misc/example_output.png)
![Result Explained](https://github.com/dsoldevila/QMPrimers/blob/master/Misc/results_explained.jpg)


### *_negative.csv
This csv table contains pairs of primer pairs and genomes that have not produced a single match.

### *_stats.txt
This simple text file contains a summary of the matching
