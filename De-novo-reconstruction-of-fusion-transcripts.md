# De novo Reconstruction of Fusion Transcripts

Fusion transcripts can be de novo reconstructed from the RNA-seq reads when the 'FusionInspector --include_Trinity' option is invoked.  Trinity will perform genome-guided de novo assembly of the reads aligned to the mini-fusion contigs. These de novo assembled transcripts are then aligned to the mini-fusion contigs using the gmap aligner.  Those Trinity-assembled transcripts that are found to correspond to fusion transcripts are identified and reported in the following output files:

* finspector.gmap_trinity_GG.fusions.fasta :  fasta file containing the de novo assembled transcript sequences.

* finspector.gmap_trinity_GG.fusions.gff3 : reconstructed fusion transcript alignments in gff3 format.

* finspector.gmap_trinity_GG.fusions.gff3.bed.sorted.bed.gz : reconstructed fusion transcript alignments in bed format, bgzip-compressed and tabix indexed (for viewing in IGV).


When the 'FusionInspector --vis' visualization option is invoked, the Trinity-reconstructed fusion transcript alignments will be made visible in the FusionInspector html report.

In the final 'finspector.FusionInspector.fusions.abridged.tsv' fusion summary output file, you'll also find a column **TrinGG_Fusion**, which will identify the de novo reconstructed transcript accessions corresponding to those fusion transcripts.


