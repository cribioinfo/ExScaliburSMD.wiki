# User setup guide

*This guide is written for Amazon Cloud Services*

Due to licensing restrictions and size limitations, there are several databases and software that need to be installed before running ExScaliburSMD. Here, we provide a step-by-step guide to install the necessary files.

## Software

### GATK

The genome analysis toolkit (GATK) has separate licensing for Academic and commercial use. Please go to https://www.broadinstitute.org/gatk/ and download. _Note: ExScalibur-SMD was tested with GATK v3.1.1 but only implements the RealignerTargetCreator, IndelRealigner, BaseQualityRecalibrator, and PrintReads tools, which really shouldn't deviate much from the v3.1.1. GATK does not support older versions, so you would either have to upload your own jar file or clone the specified version from their github respository and build it yourself._

Once you have downloaded (and decompressed) the files, you can feel free to place them anywhere in your file directory that you wish.

### Novoalign

Novoalign is a short-read aligner created by [Novocraft](http://www.novocraft.com/products/novoalign/). While there is a free academic version, many features, including multiple threading, are disabled and it is not recommended for this pipeline. If you have a license, feel free to install your licensed version anywhere that is convenient in your file directory.

### ANNOVAR

ANNOVAR is a software suite for annotating variants and is implemented in the ExScalibur pipeline. It is freely available to personal, academic and non-profit use (you must purchase a license if you are a commercial user/service provider). All of the information for getting a license can be found [here](http://www.openbioinformatics.org/annovar/annovar_download_form.php)

For personal, academic and non-profit users:

1. Click <a href="http://www.openbioinformatics.org/annovar/annovar_download_form.php" target="_blank">here</a>
2. Register with your email
3. A download link will be emailed to you shortly
4. install ANNOVAR: `tar zxvf annovar.latest.tar.gz`
5. cd into annovar installation directory, download the following databases (required by ExScalibur):
```
cd annovar/
perl annotate_variation.pl -downdb -webfrom annovar -buildver hg19 ljb26_all humandb/
perl annotate_variation.pl -downdb -webfrom annovar -buildver hg19 cosmic70 humandb/
perl annotate_variation.pl -downdb -webfrom annovar -buildver hg19 esp6500si_all humandb/
perl annotate_variation.pl -downdb -webfrom annovar -buildver hg19 1000g2014oct humandb/
perl annotate_variation.pl -downdb -webfrom annovar -buildver hg19 snp138 humandb/
perl annotate_variation.pl -downdb -webfrom annovar -buildver hg19 clinvar_20140929 humandb/
perl annotate_variation.pl -downdb -webfrom annovar -buildver hg19 refGene humandb/
```

You can install the annovar directory anywhere convenient for you. _Note: These are large files and will take a significant amount of time to download. The total size is around 31Gb_

## Reference database

### GATK Resource Bundle

The [GATK Resource Bundle](https://www.broadinstitute.org/gatk/guide/article.php?id=1213) provides several files that are required by ExScaliburSMD. 

The files can be accessed via the GSA public FTP server (click [here](https://www.broadinstitute.org/gatk/guide/article?id=1215) for up-to-date server information if the information provided has changed):

```
location: ftp.broadinstitute.org
username: gsapubftp-anonymous
password: <blank>
```
Currently, the necessary files are located: `/bundle/2.8/hg19`

**We currently only support the use of the hg19 v2.8 with ExScaliburSMD!**

For ExScaliburSMD, you must download the following files from the GATK v2.8 hg19 bundle:

* dbSNP - `dbsnp_138.hg19.vcf.gz`, `dbsnp_138.hg19.vcf.idx.gz`
* gold standard InDels - `Mills_and_1000G_gold_standard.indels.hg19.sites.vcf.gz`, `Mills_and_1000G_gold_standard.indels.hg19.sites.vcf.idx.gz`
* reference files - `ucsc.hg19.fasta.gz`, `ucsc.hg19.dict.gz`, `ucsc.hg19.fasta.fai.gz`

```
wget ftp://gsapubftp-anonymous:@ftp.broadinstitute.org/bundle/2.8/hg19/dbsnp_138.hg19.vcf.gz
wget ftp://gsapubftp-anonymous:@ftp.broadinstitute.org/bundle/2.8/hg19/dbsnp_138.hg19.vcf.idx.gz

wget ftp://gsapubftp-anonymous:@ftp.broadinstitute.org/bundle/2.8/hg19/Mills_and_1000G_gold_standard.indels.hg19.sites.vcf.gz
wget ftp://gsapubftp-anonymous:@ftp.broadinstitute.org/bundle/2.8/hg19/Mills_and_1000G_gold_standard.indels.hg19.sites.vcf.idx.gz

wget ftp://gsapubftp-anonymous:@ftp.broadinstitute.org/bundle/2.8/hg19/ucsc.hg19.fasta.gz
wget ftp://gsapubftp-anonymous:@ftp.broadinstitute.org/bundle/2.8/hg19/ucsc.hg19.dict.gz
wget ftp://gsapubftp-anonymous:@ftp.broadinstitute.org/bundle/2.8/hg19/ucsc.hg19.fasta.fai.gz
```

These files should be placed in a single directory together; however, you may choose where you wish to place this directory. After downloading these files, you will need to decompress them:

```
# Change into the directory containing all the gzip reference files
# Note: It can take some time to decompress large files
cd /my/references
gunzip *.gz
```

### Cosmic VCF File

The Catalogue of Somatic Mutations In Cancer ([COSMIC](https://cancer.sanger.ac.uk/cosmic/)) provides a variant file (VCF) of all coding mutations in COSMIC. This VCF file is called `CosmicCodingMuts.vcf.gz` and can be found under the "Download" tab on the COSMIC website (click the "VCF files" dropdown menu after loading the Download tab). You will need to register before gaining access to the file. _Note: to our knowledge COSMIC uses b37 which does not contain the 'chr' before the chromosome names like the UCSC hg19. Thus, we provide scripts to convert the file into the correct format._

1. Click [here](https://cancer.sanger.ac.uk/cosmic/register) to register
2. Wait for the verification email (can take more than 24 hours) and follow instructions to create an account
3. After you are registered, login to [COSMIC](https://cancer.sanger.ac.uk/cosmic/login)
4. Click the "Download" tab
5. Click the "VCF files" dropdown menu
6. Click the "CosmicCodingMuts.vcf.gz" file name ([direct link](https://cancer.sanger.ac.uk/files/cosmic/current_release/VCF/CosmicCodingMuts.vcf.gz))
7. After you have downloaded the file, you will need to decompress it: `gunzip CosmicCodingMuts.vcf.gz`
8. Since this is based off of b37, we need to convert it using the ExScaliburSMD utility script `FormatCosmicVcf.sh`

The usage statement from `FormatCosmicVcf.sh`:

```
--------------------------------------------------------------------------------
FormatCosmicVcf.sh: A tool to format the COSMIC VCF file for ExScaliburSMD
Copyright 2014, Center for Research Informatics <cri.uchicago.edu>
University of Chicago
--------------------------------------------------------------------------------
usage: -i <CosmicCodingMuts.vcf> -o <FormattedCosmicMuts.vcf> -d <ucsc.hg19.dict> 

-i	Input CosmicCodingMuts.vcf file as downloaded from COSMIC
-o	Output formatted COSMIC VCF file
-d	Path to the GATK hg19 bundle's sequence dictionary file
```

Run this on your downloaded file:

```
# Need to load the picard module
module load picard/1.123
# Need to load the ExScaliburSMD module
module load ExScaliburSMD/1.0.0
# Now, run the command
FormatCosmicVcf.sh -i CosmicCodingMuts.vcf -o /my/references/CosmicCodingMuts.hg19.vcf -d /my/references/ucsc.hg19.dict
```

## User install configuration file

Once you have installed all the necessary tools and files, you need to create a simple configuration file that can be used on all future runs of ExScalibur. Using your favorite text editor, please create a configuration file of the following format:

**Without Novoalign**

```
[REFERENCE]
referenceseq = /full/path/to/ucsc.hg19.fasta
sequence_dictionary = /full/path/to/ucsc.hg19.dict
exons_bed = /group/referenceFiles/Homo_sapiens/UCSC/hg19/Annotation/Genes/hg19.exons.refGene.bed
knowndb = /full/path/to/dbsnp_138.hg19.vcf
knownindel = /full/path/to/Mills_and_1000G_gold_standard.indels.hg19.vcf
cosmic = /full/path/to/CosmicCodingMuts.hg19.vcf

[SOFTWARE]
annovar_db = /full/path/to/annovar/humandb
annovar_path = /full/path/to/annovar
gatk_jar = /full/path/to/GenomeAnalysisTK.jar
mutect_jar = /full/path/to/mutect-1.1.7.jar
```

**With Novoalign**

```
[REFERENCE]
referenceseq = /full/path/to/ucsc.hg19.fasta
sequence_dictionary = /full/path/to/ucsc.hg19.dict
exons_bed = /group/referenceFiles/Homo_sapiens/UCSC/hg19/Annotation/Genes/hg19.exons.refGene.bed
knowndb = /full/path/to/dbsnp_138.hg19.vcf
knownindel = /full/path/to/Mills_and_1000G_gold_standard.indels.hg19.vcf
cosmic = /full/path/to/CosmicCodingMuts.hg19.vcf
novoalign_index = /full/path/to/Novoalign/Genome.nix

[SOFTWARE]
annovar_db = /full/path/to/annovar/humandb
annovar_path = /full/path/to/annovar
gatk_jar = /full/path/to/GenomeAnalysisTK.jar
mutect_jar = /full/path/to/mutect-1.1.7.jar
novoalign = /full/path/to/Novoalign/novoalign
```

*Note: the `novoalign` option should be the full path to the Novoalign execuable usually called `novoalign`*

## Create reference index files

To run BWA or Novoalign, the reference fasta file must be indexed. If you installed all of the required files from the GATK Bundle and placed them in the same directory, you will have the required samtools-based index (i.e., `ucsc.hg19.fasta.fai`) and the Picard-based reference sequence dictionary (i.e., `ucsc.hg19.dict`). 

**On the rare chance that you need to create the samtools reference index and Picard sequence dictionary files, please run the following commands:**

```
module load samtools/0.1.19
module load picard/1.123

samtools faidx /path/to/ucsc.hg19.fasta
java -Xmx 4G -jar ${PICARD}/CreateSequenceDictionary.jar \
    REFERENCE=/path/to/ucsc.hg19.fasta \
    OUTPUT=/path/to/ucsc.hg19.dict
```

### Create BWA index

To create the several reference index files required by BWA, please run the following command:

```
module load bwa/0.7.10

bwa index /path/to/ucsc.hg19.fasta
```

This may take a significant amount of time, and will create the following binary files:

```
ucsc.hg19.fasta.amb
ucsc.hg19.fasta.ann
ucsc.hg19.fasta.bwt
ucsc.hg19.fasta.pac
ucsc.hg19.fasta.sa
```

**NOTE: It is necessary that ALL of the reference index files are in the same directory**

### Create Novoalign index

After you have installed Novoalign, you will need to create an index suitable for the aligner. To do so, please run the following command:

```
/path/to/Novoalign/novoindex /path/to/reference/directory/ucsc.hg19.nix /path/to/reference/directory/ucsc.hg19.fasta
```