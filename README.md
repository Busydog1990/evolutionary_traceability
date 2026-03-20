Function Description:
This function calculates bidirectional evolutionary traceability scores (LtoP and PtoL) for aligned SSP motif sequences. 
It takes two FASTA files containing multiple sequence alignments of plant and protist SSP homologs, respectively. 
For each alignment column, it computes:
LtoP (Land plant to Protistan): the average frequency at which amino acid residues observed in the plant sequencesare also found in the protist sequences, weighted by their frequency in plants.
PtoL (Protistan to Land plant): the average frequency at which residues observed in the protist sequences are also found in the plant sequences, weighted by their frequency in protists.
Gap characters are included in the denominator (total sequence count) but excluded from the numerator, ensuring that missing data contribute neutrally to the score. The output is a data frame with one row per alignment position,
containing the position index and the two traceability scores. High scores indicate strong conservation of the amino acid state across the two groups, supporting deep evolutionary constraint.

Evolutionary_Traceability_Calculation.html 

The HTML report Evolutionary_Traceability_Calculation.html contains the full analysis, including:
Detailed explanation of the traceability metric
Input alignments (if included)
Calculated scores for each SSP family

Aligned protein of plant SSP: *_align_plant.fas
Aligned protein of protist SSP: *_align_protist.fasta
