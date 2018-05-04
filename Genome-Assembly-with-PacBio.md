Genome Assembly with PacBio



## Output files from Canu
(http://canu.readthedocs.io/en/latest/tutorial.html#outputs)
### READS

<p>e_faecium.correctedReads.fasta.gz - The reads after correction.

e_faecium.trimmedReads.fasta.gz - The corrected reads after overlap based trimming.

### SEQUENCE
e_faecium.contigs.fasta - Everything which could be assembled and is the primary assembly, including both unique and repetitive elements.

e_faecium.unitigs.fasta - Contigs, split at alternate paths in the graph.

e_faecium.unassembled.fasta - Reads and low-coverage contigs which could not be incorporated into the primary assembly. 