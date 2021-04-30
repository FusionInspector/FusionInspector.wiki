# FusionInspector on Single Cell Transcriptomes

FusionInspector supports single cell transcriptome data from SmartSeq2, which typically involves having sets of pairs of fastq files where each individual read pair corresponds to a single cell.

The process for running FusionInspector on such data involves:

- Defining your input data sets using a 'samples.txt' file with the following format (tab-delimited):

```
cellnameA    /path/to/cellA_1.fastq.gz     /path/to/cellA_2.fastq.gz
cellnameB    /path/to/cellB_1.fastq.gz     /path/to/cellB_2.fastq.gz
....
cellnameZ    /path/to/cellZ_1.fastq.gz     /path/to/cellZ_2.fastq.gz
```

- Define batches of cells for FusionInspector according to N cells per execution (typically, we use N=24):

```
${FusionInspector_BASEDIR}/util/sc/prep_distributed_jobs.py \
    --sample_sheet  samples.txt \
    --cells_per_job 24 \
    --output_dir FI_SingleCellPE
```

- Generate FusionInspector commands for execution

```
${FusionInspector_BASEDIR}/util/sc/write_sc_FI_cmds.py \
    --batches_list_file FI_SingleCellPE.batches.list \
    --genome_lib_dir ${CTAT_GENOME_LIB} \
    --fusions fusion_targets.txt \
     > SingleCellPE.batches.FI.cmds
```

>The 'fusion_targets.txt' file contains the list of fusions to target, as in a standard FusionInspector run.


- Execute the commands using multithreading:

```
${FusionInspector_BASEDIR}/util/sc/run_distributed_jobs_locally.py \
    --cmds_file SingleCellPE.batches.FI.cmds \
    --num_parallel_exec ${CPU} \
    --genome_lib_dir ${CTAT_GENOME_LIB}
```

>The above first loads the genome into shared memory, and then runs parallel executions of FusionInspector on the batches of single cell transcriptomes.

- Aggregate fusion predictions and generate cell-level fusion findings

The following aggregates results from each of the batches of cells and generates a final FusionInspector report yielding the fusion results.

```
${FusionInspector_BASEDIR}/util/sc/aggregate_and_deconvolve_fusion_outputs.py \
    --batches_list_file  FI_SingleCellPE.batches.list \
    --output_prefix FI_SingleCellPE

```

See the files 'FI_SingleCellPE.fusions.tsv' and 'FI_SingleCellPE.fusions.abridged.tsv' with standard formatting from FusionInspector, but including a 'Cell' column to indicate which cell the fusion was identified in.


>For an example of how fusion-detection at single cell resolution was performed, see [Jerby-Arnon et al. Opposing immune and genetic mechanisms shape oncogenic programs in synovial sarcoma, Nat Med. 2021 Feb;27(2):289-300](https://www.nature.com/articles/s41591-020-01212-6)

