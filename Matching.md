# Matching
## Understanding Output Data
### *_positive.csv
This csv table contains all the matches that has found during the matching. The information that is saved is:
* **id**: A number that identifies unequivocally each match in the table.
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

Here we can see a descriptive image of the explained above:

