# Genome Assembly with PacBio


8 contigs were generated when performing genome assembly using Canu and only the pacbio reads as shown below the the command line snippet from the Canu report.

![](https://github.com/MohammedAlJaff/GenomeAnalysisProject/blob/develop/images/canu_assembly_contigs.png)


## Output files from Canu
(http://canu.readthedocs.io/en/latest/tutorial.html#outputs)
### READS

_e_faecium.correctedReads.fasta.gz_ - The reads after correction.

_e_faecium.trimmedReads.fasta.gz_ - The corrected reads after overlap based trimming.

### SEQUENCE
_e_faecium.contigs.fasta_ - Everything which could be assembled and is the primary assembly, including both unique and repetitive elements.

_e_faecium.unitigs.fasta_ - Contigs, split at alternate paths in the graph.

_e_faecium.unassembled.fasta_ - Reads and low-coverage contigs which could not be incorporated into the primary assembly. 