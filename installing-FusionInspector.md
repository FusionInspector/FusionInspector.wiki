# Installing FusionInspector


## Software requirements:

FusionInspector requires the following companion software tools to be installed:

* [FusionInspector](https://github.com/FusionInspector/FusionInspector/releases) software itself, of course.

* [STAR](https://github.com/alexdobin/STAR)
  * currently using version 2.6.1a
  * you can use a newer version of STAR, but it may not be compatible with the plug-n-play data resource lib described below.

* [samtools](https://sourceforge.net/projects/samtools/files/samtools/) (modern versions, 1.3+)

* Perl module: Set::IntervalTree
  * can be installed like so:
        sudo perl -MCPAN -e shell
        install Set::IntervalTree
        quit

>Note, the [cpanm](http://www.cpan.org/modules/INSTALL.html) tool is a useful alternative for local installations of Perl modules.


### [Optional, but recommended] for de novo reconstruction of fusion transcripts

The following are needed if you want to perform de novo reconstruction of fusion transcripts

* [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) (Even if you do not wish to de novo assemble fusion transcripts, components of the Trinity software are still required.)

* [GMAP](http://research-pub.gene.com/gmap/) is required if you perform the Trinity de novo reconstruction and used to align the Trinity transcripts back to the fusion contigs.

>Be sure STAR, samtools, and bgzip are available via your PATH env var setting, and create env var TRINITY_HOME set to the Trinity installation directory.**

## Data requirements

FusionInspector is a component of the [Trinity Cancer Transcriptome Analysis Toolkit](https://github.com/NCIP/Trinity_CTAT/wiki), and as with the other fusion-transcriptome components of CTAT, FusionInspector leverages the [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki) data resources.  Visit the [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki) website for links to existing data resources for human fusion transcript detection, or instructions on how to build your own data resources for use with CTAT.


## Other Installation Alternatives

### Docker

FusionInspector is available on DockerHub at <https://hub.docker.com/r/trinityctat/fusioninspector>

An example of running FusionInspector would be like so:

``` bash
TESTDIR=/data/test
fusion_files_list="${TESTDIR}/fusion_targets.A.txt,${TESTDIR}/fusion_targets.B.txt,${TESTDIR}/fusion_targets.C.txt"
left_fq="${TESTDIR}/test.reads_1.fastq.gz"
right_fq="${TESTDIR}/test.reads_2.fastq.gz"

docker run -v `pwd`:/data --rm trinityctat/fusioninspector:latest FusionInspector  \
       --fusions $fusion_files_list \
       --out_dir ${TESTDIR}/FusionInspector-by-docker \
       --left_fq ${left_fq} \
       --right_fq ${right_fq} \
       --genome_lib /data/${CTAT_GENOME_LIB}/ctat_genome_lib_build_dir  \
       --out_prefix finspector \
       --vis \
       --include_Trinity \
       --examine_coding_effect \
       --extract_fusion_reads_file FusionInspector-pe_samples/fusion_reads 
```

If you'd like to explore a working example of the above, you can do so within the FusionInspector codebase.

Just do the following:

``` bash
    cd FusionInspector/Docker
    ./__test_run_Docker.sh
```

and it should download a CTAT genome lib and then run the provided sample data using the Docker image.
