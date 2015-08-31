# What is ExScaliburSMD?

ExScaliburSMD is part of the ExScalibur pipeline series for analyzing whole-exome sequencing data. Specifically, ExScaliburSMD is for analyzing tumor/normal paired experiments on Amazon Cloud EC2.

# Highlights

* Scalable (freedom to choose the necessary computing power via Amazon EC2)
* Automated (implemented in [BigDataScript](http://pcingola.github.io/BigDataScript/)
* Robust (multiple aligners, multiple somatic variant detectors and custom filters)
* Customizable (although we have carefully chosen the default parameters, advanced users can fine tune software parameters)
* Reproducible (all command-line arguments and logs are organized)
* Visualization (optional [R Shiny](http://shiny.rstudio.com) dynamic web app for visualizing project results and quality metrics)

# Pipeline Overview
![exscalibur-overview](http://journals.plos.org/plosone/article/figure/image?size=large&id=info:doi/10.1371/journal.pone.0135800.g001)

# Software

## Aligners

* [bwa aln](http://bio-bwa.sourceforge.net/bwa.shtml)
* [bwa mem](http://bio-bwa.sourceforge.net/bwa.shtml)
* [Novoalign](http://www.novocraft.com/) (_requires license_)

## Somatic Mutation Detection

* [MuTect](http://www.broadinstitute.org/cancer/cga/mutect) (_requires credentials_)
* [Shimmer](https://github.com/nhansen/Shimmer)
* [SomaticSniper](http://gmt.genome.wustl.edu/packages/somatic-sniper/)
* [Strelka](https://sites.google.com/site/strelkasomaticvariantcaller/)
* [VarScan2](http://varscan.sourceforge.net/)
* [Virmid](http://sourceforge.net/projects/virmid/)

