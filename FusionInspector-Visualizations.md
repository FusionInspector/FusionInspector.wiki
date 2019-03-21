## Visualizing the Fusion Evidence

When the `--prep_for_IGV` parameter is specified, a number of files as shown below are generated for viewing in the IGV (or other) genome browser:


    finspector.fa : the candidate fusion-gene contigs (if you copy things elsewhere, make sure to als copy the index file finspector.fa.fai)
    finspector.bed : the reference gene structure annotations for fusion partners
    finspector.junction_reads.bam : alignments of the breakpoint-junction supporting reads.
    finspector.spanning_reads.bam : alignments of the breakpoint-spanning paired-end reads.

An example of viewing a fusion candidate with recovered read evidence using IGV is shown below. 

You can load the 'finspector.fa' as a 'new genome' and then load up the various gtf and bam files for viewing, or simply run a command like so (assuming you have IGV installed and the 'igv.sh' script in your PATH setting):

    %  igv.sh -g `pwd`/finspector.fa \
    `pwd`/finspector.gtf,`pwd`/finspector.spanning_reads.bam,`pwd`/finspector.junction_reads.bam

Alternatively, if you want to load the fusion evidence using IGV's graphical menu options, do the following:

Use `Menu->Genomes->Create .genome File`, then choose the name and description yourself, then add the following files which you can find in FusionInspector-inspect folder:

```
finspector.fa # Make sure the index file finspector.fa.fai is in the same folder
finspector.gtf # use this for 'Genes'
cytoBand.txt  # use this for 'optional Cytoband'
```

Your IGV 'minigenome' is now ready but has no reads loaded yet. To do that, select your freshly created minigenome from the drop-down list and proceed to add add the bam files by 
choosing `File -> Load from File ...`

```
finspector.junction_reads.bam  # make sure the corresponding *.bam.bai files ...
finspector.spanning_reads.bam  # ... are in the same folder
```

The view (from invoking `igv.sh` or the manual steps) would look similar to this:

<img src="https://raw.githubusercontent.com/wiki/FusionInspector/FusionInspector/images/finspector_bcr--abl.png" />


where you can readily examine the paired-end and split-read evidence for any of the supported fusions. 

