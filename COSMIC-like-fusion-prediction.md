# COSMIC-like or Artifact-like Fusion Analysis

There are certain features of predicted fusion transcripts that when evaluated together can help reason about the quality of evidence supporting the fusion transcript and whether or not the fusion is likely to be biologically relevant as opposed to being derived from an experimental or bioinformatic artifact. 

For example, a moderately to highly expressed fusion transcript is found between two different genes. The genes have little detectable sequence similarity between them and so are unlikely to produce experimental RT-artifacts or have fusion evidence reads derive from mis-mapped reads. Also, the fusion breakpoint exists between exons that are normally involved in splicing in the unfused genes. In this case, we have little reason to suspect that the putative fusion is anything other than a bonafide fusion transcript.

In another example, we find a lowly expressed fusion transcript prediction where both unfused partners are each expressed at very high levels.  The computed fusion allelic ratio is found to be very low. The fusion transcript breakpoint occurs at reference gene splice sites. We don't detect any pattern of microhomologies between the two genes that would lead us to suspect that read mis-mappings or RT-artifacts could be contributing to our findings. Perhaps there is a low level of cis- or trans-splicing derived from the highly expressed fusion partners. We might not prioritize this fusion as likely to be biologically relevant based on these data alone.

In a third example, we find a moderately to highly expressed fusion derived from two fusion partner genes that are each themselves (as unfused) expressed at moderate to high levels. The fusion transcript breakpoints are found to coincide with sites of microhomology between the two fusion partner genes and the breakpoint does not coincide with reference gene structure exon boundaries. Furthermore, the fusion breakpoints do not match canonical splice signals as would be expected from a spliced fusion product. In this case, the data suggest that the fusion transcript derives from a likely RT-artifact and not a biologically relevant result.


To facilitate this kind of reasoning about predictred fusion transcripts and prioritizing candidates for further study, FusionInspector captures and reports characteristics of relevance including:

- fusion expression levels (FFPM)
- [fusion allelic ratios](https://github.com/FusionInspector/FusionInspector/wiki/FusionInspector-Outputs-Described#fusion-allelic-ratio) (FAR)
- expression levels for each the unfused gene partners (counter FFPM)
- fusion transcript breakpoint characteristics: fusion transcript breakpoints at reference annotation splice sites (annot splice) and whether or not the splice site has canonical dinucleotide splice site boundaries.
- number of microhomologies observed between the fusion partner genes and distance of the nearest site of microhomology to the fusion breakpoint.


FusionInspector generates plots to help guide interpretation of these features.

With the '--incl_microH_expr_brkpt_plots' parameter enabled, FusionInspector generates 'fusion-stingray' and 'fusion-expression-breakpoint-microhomology' plots in pdf format. 

The 'fusion-stingray' plot presents the fusion allelic ratio (FAR) data like so:

<img src="images/Stingray_FAR_fusion_plot.png" alt="fusion FAR stingray plot" />

The above plots both the left (5') FAR in the upper half and the right (3') FAR in the bottom half of the plot. Shown here are FAR values observed for COSMIC fusions, GTEx normal fusions, and those fusions we found in TCGA and not GTEx (presumed enriched for tumor-relevant fusions).  The position of the data point indicates the FAR based on each fusion gene partner (y-axis) and the expression of the fusion transcript itself (x-axis). Specific fusion examples below will detail how this is useful.

Another plot useful for exploring sequence and expression characteristics of fusions is the expression-breakpoint-microhomology plot, detailed below:

<img src="images/fusion-expression-breakpoint-microhomology-plot.png" alt="fusion-expression-breakpoint-microhomology plot" />

The above expression-breakpoint-microhomology plot includes several useful features for interrogating predicted fusion transcripts.  The fusion gene partners are each drawn with their (isoform-collapsed) exon structures along the X and Y axes. Fusion breakpoints are plotted according to positions in each gene, with size, shape, and color corresponding to expression level, consensus/nonconsensus splice signals at the breakpoint, and whether the breakpoint coincides with a reference gene exon boundary, respectively. 


An example for COSMIC fusion TMPRSS2--ERG is shown below:

<img src="images/TMPRSS2--ERG.expression_micro_stingray_plot.png" alt="TMPRSS2--ERG.expression_micro_stingray_plot.png" />

Attributes of TMPRSS2--ERG that we can glean from the above plot include: from the fusion FAR stringray plot, we observe low to moderate fusion expression levels with the fusion typically more highly expressed than the unfused alleles. From the expression-breakpoint-microhomology plot, we observe multiple fusion isoforms that exist with some isoforms more highly expressed than others. All of the isoforms coincide with reference gene structure exon boundaries and none look to be at or neighboring sites of microhomology. Of course, TMPRSS2--ERG is one of the best known cancer fusions and what we see here is a flagship example for qualities of a hallmark biologically relevant fusion.

Another example we observe is for predicted fusion VIM--GFAP:

<img src="images/VIM--GFAP.micro_expr_brkpt_plot.png" alt="VIM--GFAP.micro_expr_brkpt_plot.png" />

Here are there are many fusion isoforms, some lowly expressed and others very highly expressed. From the FAR stingray plot, we observe that those fusion isoforms that are highly expressed correspond to very low fusion allelic ratios (and so the unfused counterparts must be very highly expressed). From the expression-breakpoint-microhomology plot, we find that the most highly expressed fusions correspond to nonconsensus splice breakpoints and have multiple microhomologies in close proximity to the breakpoint. This strongly suggests that those highly expressed fusion isoforms are more likely to be RT-artifacts and not biologically relevant.  There are other fusion isoforms (represented as small purple dots) that could very well be real - but if the unfused genes are expressed at high levels, they could reflect some background rate of cis- or trans-spliced product and considered suspicious.

# Predicting COSMIC-like fusions

COSMIC fusions - used as a proxy for biologically-relevant/functional fusions - tend to have certain characteristics in common, such as moderate to high expression, 3'-FAR that exceeds 5'-FAR, lack of microhomologies proximal to the fusion breakpoint, and agreement of the fusion breakpoint with reference exon splice sites. Other groups of fusion transcript predictions are often found with microhomology enrichments and expression characteristics that suggest bioinformatic or RT-artifacts.  Using machine learning, we built and trained a predictor to assign fusions to the following categories:

- cosmic-peak-enriched : has features found enriched among many COSMIC fusions such as TMPRSS2--ERG, FGFR3--TACC3, BCR--ABL1 and many others.
- cosmic-like : has features similar to at least two other known COSMIC fusions.
- high_counter_evidence : the unfused fusion partner genes are very highly expressed, far more than the fusion transcript, and hence the fusion transcript might reflect some background level of cis- or trans- splicing.
- expr_microH_RT_artifact? : plenty of microhomologies exist and are proximal to the breakpoint, and the unfused fusion gene partners are highly expressed - features suggestive of being an RT artifact. Note, the '?' intentionally reflects our suspicion of the fusion call.
- high_FAR_microH_bioinf_artifact? - the exceptionally high fusion allelic ratio coupled with microhomologies near the breakpoint are highly suggestive of a read mis-mapping / bioinformatic artifact.


To obtain the above predictions for fusions when running FusionInspector, invoke the '--predict_cosmic_like' parameter.


# Additional software installation requirements

For the above operations to work in FusionInspector, you must have the [R software](https://www.r-project.org/) installed along with the following R packages:

```bash
# launch R
R

# install packages
>install.packages("BiocManager", repos="http://cran.us.r-project.org")
>BiocManager::install("argparse")
>BiocManager::install("tidyverse")
>BiocManager::install("cowplot")
>BiocManager::install("ranger")

```

