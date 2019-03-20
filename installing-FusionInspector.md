# Installing FusionInspector


### Software requirements:

FusionInspector requires the following companion software tools to be installed:

* [FusionInspector](https://github.com/FusionInspector/FusionInspector/releases) software itself, of course.

* [STAR](https://github.com/alexdobin/STAR) (obtain the very latest development version of STAR via 'git clone')

* [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) (Even if you do not wish to de novo assemble fusion transcripts, components of the Trinity software are still required.)

* [GMAP](http://research-pub.gene.com/gmap/) is required if you perform the Trinity de novo reconstruction and used to align the Trinity transcripts back to the fusion contigs.

* [samtools](https://sourceforge.net/projects/samtools/files/samtools/) (modern versions, 1.3+)

* [bgzip from the htslib package](https://github.com/samtools/htslib/releases/tag/1.3) 

* And the following non-standard Perl modules:

   * URI::Escape

   * Set::IntervalTree

   * DB_File

>The [cpanm](http://www.cpan.org/modules/INSTALL.html) tool is useful for local installations of these.

**Be sure STAR, samtools, and bgzip are available via your PATH env var setting, and create env var TRINITY_HOME set to the Trinity installation directory.**

## 3 ways to get started:
1. git clone https://github.com/FusionInspector/FusionInspector.git
2. [Conda installation](https://github.com/FusionInspector/FusionInspector/wiki/Conda-installation)
3. [Galaxy toolshed installation of the tool](https://github.com/FusionInspector/FusionInspector/wiki/Galaxy-toolshed-installation-of-the-tool)
4. Run this tool via our [Trinity CTAT Galaxy Portal](https://galaxy.ncgas-trinity.indiana.edu).

### Data requirements

FusionInspector is a component of the [Trinity Cancer Transcriptome Analysis Toolkit](https://github.com/NCIP/Trinity_CTAT/wiki), and as with the other fusion-transcriptome components of CTAT, FusionInspector leverages the [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki) data resources.  Visit the [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki) website for links to existing data resources for human fusion transcript detection, or instructions on how to build your own data resources for use with CTAT.
