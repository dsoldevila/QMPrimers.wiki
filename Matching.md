# Matching

## Howto: Graphical Interface Mode

## Howto: Command Line Mode

## Understanding Output Data
### *_positive.csv
This csv table contains all the matches that has found during the matching. The information that is saved is:
* **id**: A number that identifies unequivocally each match in the table.
* **primerPair**: Primer Pair identifier. That's because it's possible to find multiple entries for the same genome and primer pair. 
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
