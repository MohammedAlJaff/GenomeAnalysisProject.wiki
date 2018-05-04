Genome Assembly with PacBio



## output files from Canu 
### READS

<prefix>.correctedReads.fasta.gz - The reads after correction.
<prefix>.trimmedReads.fasta.gz - The corrected reads after overlap based trimming.

### SEQUENCE
<prefix>.contigs.fasta - Everything which could be assembled and is the primary assembly, including both unique and repetitive elements.
<prefix>.unitigs.fasta
Contigs, split at alternate paths in the graph.
<prefix>.unassembled.fasta
Reads and low-coverage contigs which could not be incorporated into the primary assembly. 