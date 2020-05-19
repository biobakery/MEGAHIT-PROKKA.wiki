# MEGAHIT + PROKKA Tutorial

**The goal of this lab will be to learn how to assemble metagenomic data using MEGAHIT, evaluate the assembly quality using QUAST and Bandage, and conduct annotation of assembled contigs using PROKKA**

_Many of the examples provided below were graciously provided by Dr. Harriet Alexander, Dr. Phil Brooks and Dr. C. Titus Brown taught via the [Environmental Metagenomic Workshop](https://2017-cicese-metagenomics.readthedocs.io/en/latest/) at CICESE_

***
- [Lab Setup](#lab-setup)
  * [Changing to our Workspace](#changing-to-our-workspace)
  * [Download Input Sequence Datasets](#download-input-sequence-datasets)
  * [Installing Bandage](#installing-bandage)
- [Running MEGAHIT](#running-megahit)
- [Assessing Assembly Quality](#assessing-assembly-quality)
  * [MetaQUAST](#metaquast)
- [Visualizing Contigs with Bandage](#visualizing-contigs-with-bandage)
- [Annotating Contigs using PROKKA](#annotating-contigs-using-prokka)
  * [Running PROKKA](#running-prokka)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>
***

### Lab Setup

Most of the tools we are going to be using for this workshop are already installed on our instance for us. We will need to change directories to our workspace and install the Bandage software that is used later on in the lab.

#### Changing to our Workspace

Let's start off by changing to the assembly directory which can be found within the   

`/home/hutlab_public/Tutorials` directory:

```console
hutlab_public@biobakery:~$ cd ~/Tutorials
hutlab_public@biobakery:Tutorials$ cd assembly
hutlab_public@biobakery:assembly$ mkdir -p input output/annotation output/qc
```

#### Download Input Sequence Datasets

We can grab the datasets used in this lab and extract them using the `gunzip` command:

```console
hutlab_public@biobakery:assembly$ cd input
hutlab_public@biobakery:input$ curl -O https://s3-us-west-1.amazonaws.com/dib-training.ucdavis.edu/metagenomics-scripps-2016-10-12/SRR1976948.abundtrim.subset.pe.fq.gz
hutlab_public@biobakery:input$ curl -O https://s3-us-west-1.amazonaws.com/dib-training.ucdavis.edu/metagenomics-scripps-2016-10-12/SRR1977249.abundtrim.subset.pe.fq.gz
hutlab_public@biobakery:input$ gunzip SRR1976948.abundtrim.subset.pe.fq.gz 
hutlab_public@biobakery:input$ gunzip SRR1977249.abundtrim.subset.pe.fq.gz
input/SRR1976948.abundtrim.subset.pe.fq
input/SRR1977249.abundtrim.subset.pe.fq
```

#### Installing Bandage

The final setup step we will need to do is installing Bandage, which we will use to visualize our assembled contigs. 

Grab the software from the project website and uncompress it:

```console
hutlab_public@biobakery:assembly$ cd ~/Downloads
hutlab_public@biobakery:Downloads$ curl -LO https://github.com/rrwick/Bandage/releases/download/v0.8.1/Bandage_Ubuntu_static_v0_8_1.zip
hutlab_public@biobakery:Downloads$ unzip Bandage_Ubuntu_static_v0_8_1.zip
Archive:  Bandage_Ubuntu_dynamic_v0_8_1.zip
  inflating: Bandage                 
  inflating: sample_LastGraph        
```

Let's move this file to a more central location where it will be easy to execute:

```console
hutlab_public@biobakery:Downloads$ sudo mv Bandage /usr/local/bin/
```

### Running MEGAHIT

We can jump right into assembling our genomes using MEGAHIT. MEGAHIT was developed to work on "normal" workstations 
in a reasonable amount of time. 

Lets get a detailed list of options that can be supplied to MEGAHIT using the `--help` option:

```console
hutlab_public@biobakery:Downloads$ cd ~/Tutorials/assembly/
hutlab_public@biobakery:assembly$ megahit --help
MEGAHIT v1.1.3

Copyright (c) The University of Hong Kong & L3 Bioinformatics Limited
contact: Dinghua Li <dhli@cs.hku.hk>

Usage:
  megahit [options] {-1 <pe1> -2 <pe2> | --12 <pe12> | -r <se>} [-o <out_dir>]

  Input options that can be specified for multiple times (supporting plain text and gz/bz2 extensions)
    -1                       <pe1>          comma-separated list of fasta/q paired-end #1 files, paired with files in <pe2>
    -2                       <pe2>          comma-separated list of fasta/q paired-end #2 files, paired with files in <pe1>
    --12                     <pe12>         comma-separated list of interleaved fasta/q paired-end files
    -r/--read                <se>           comma-separated list of fasta/q single-end files

    ...

  Output options:
    -o/--out-dir             <string>       output directory [./megahit_out]
    --out-prefix             <string>       output prefix (the contig file will be OUT_DIR/OUT_PREFIX.contigs.fa)
    --min-contig-len         <int>          minimum length of contigs to output [200]
    --keep-tmp-files                        keep all temporary files
    --tmp-dir                <string>       set temp directory
```

In our case we will want to supply our paired-end sequence file using the `--12` option and provide the `/home/hutlab_public/labs/assembly/output/megahit` directory as
the output directory using the `-o` option.

***
**Exercise #1**: Start a MEGAHIT assembly by providing our paired-end sequence files using the `--12` option and supply the output directory using the `-o` option.
***

```console
hutlab_public@biobakery:assembly$ megahit --12 input/SRR1976948.abundtrim.subset.pe.fq,input/SRR1977249.abundtrim.subset.pe.fq -o output/megahit

6.0Gb memory in total.
Using: 5.689Gb.
MEGAHIT v1.1.3
--- [Thu May 23 13:26:05 2019] Start assembly. Number of CPU threads 1 ---
--- [Thu May 23 13:26:05 2019] Available memory: 6786772992, used: 6108095692
--- [Thu May 23 13:26:05 2019] Converting reads to binaries ---
    [read_lib_functions-inl.h  : 209]     Lib 0 (SRR1976948.abundtrim.subset.pe.fq): interleaved, 2926154 reads, 251 max length
    [read_lib_functions-inl.h  : 209]     Lib 1 (SRR1977249.abundtrim.subset.pe.fq): interleaved, 3340976 reads, 251 max length

```

**In the essence of time we are going to let this assembly run and move onto some pre-computed contigs for our downstream analysis**

**These finished assemblies can be found under the following directory:**

* `/home/hutlab_public/Tutorials/assembly/output/contigs/megahit_finished/`

### Assessing Assembly Quality

Assessing the quality of a metagenomic assembly is vastly different in comparison to a single genome assembly. Just the standard metrics (N50, number of contigs, contig length) may not be enough to give us an accurate picture. We will explore some of the more surface-level statistics available to us and return to this topic later in the lab to discuss more relevant ways to assess assembly quality.

#### MetaQUAST
The log file generated by MEGAHIT gives us a very quick peek into the quality of our assembly but we generate even more statistics by making use of the MetaQUAST package.

Let's start out by looking to see what options we can pass to MetaQUAST:

```console
hutlab_public@biobakery:assembly$ metaquast.py --help
MetaQUAST: QUality ASsessment Tool for Metagenome Assemblies
Version: 4.6.3

Usage: python /usr/local/bin/metaquast.py [options] <files_with_contigs>

Options:
-o  --output-dir  <dirname>   Directory to store all result files [default: quast_results/results_<datetime>]
-R   <filename,filename,...>  Comma-separated list of reference genomes or directory with reference genomes
--references-list <filename>  Text file with list of reference genomes for downloading from NCBI
-G  --genes       <filename>  File with gene coordinates in the references (GFF, BED, NCBI or TXT)
-O  --operons     <filename>  File with operon coordinates in the reference (GFF, BED, NCBI or TXT)
-m  --min-contig  <int>       Lower threshold for contig length [default: 500]
-t  --threads     <int>       Maximum number of threads [default: 25% of CPUs]
...
```

Since we aren't interested in any reference genomes to generate mapping statistics too we only need to provide the `--max-ref-number 0` option, the `--output-dir` option, and our contig files.

***
**Exercise #2**: Run MetaQUAST on our assembled contigs to produce summary statistics. Write the output reports to the `/home/hutlab_public/Tutorials/assembly/output/qc/megahit-report` directory. 
***

```console
assembly$ metaquast.py --max-ref-number 0 --output-dir output/qc/megahit-report output/contigs/megahit_finished/final.contigs.fa 
```

QUAST generates both a text based report and a HTML web-based graphical report:

**Text Report**: `/home/hutlab_public/Tutorials/assembly/output/qc/megahit-report/combined-report.txt`

**HTML Report**: `/home/hutlab_public/Tutorials/assembly/assembly/qc/megahit-report/report.html`

Let's go ahead and open up our HTML report in Firefox:

```console
hutlab_public@biobakery:assembly$ firefox output/qc/megahit-report/report.html &
```

![QUAST: HTML Report](https://github.com/biobakery/physalia-workshop/raw/master/assets/img/labs/lab_14_quast.png)

In absence of supplying any reference genomes to attempt to align our contigs against the SILVA 16S database is used to BLAST and identify any potential genomes. These results are not very exciting but we can play around with some of the functionality to explore the different functionality metaQUAST provides to us.

***
**Exercise #3**: Explore the features available in the metaQUAST HTML report. Specifically take a look at the graph and Icarus contig viewer.
***


Using a quality report of one assembly by itself does give us some key metrics to know when our assemblies are of the lowest quality but things become harder when we try to differentiate between good, OK and bad assemblies. In some cases it is helpful to have multiple assemblies (generated using different *k*-mer sizes or using different software) and compare them against each other to see how vast (or small) some of the statistics differ.


### Visualizing Contigs with Bandage

Bandage allows us to examine the de Bruijn graphs created by several of the more popular assemblers (Velvet, SPAdes, MEGAHIT, etc.) and visualizes the paths that were taken in creating the contigs that were produced. We can use this information to again get an idea of how well each assembler my have performed but even more exciting is that by visualizing the paths used in constructing the contigs we can potentially identify loops and dead-ends which could be candidates to be fixed.

To load our MEGAHIT contigs into Bandage we will first need to convert them into FASTG format using the `megahit_toolkit` application:

```console
hutlab_public@biobakery:qc$ cd output/contigs/megahit_finished/intermediate_contigs/
hutlab_public@biobakery:intermediate_contigs$ megahit_toolkit contig2fastg 99 k99.contigs.fa > k99.fastg
hutlab_public@biobakery:intermediate_contigs$ cp k99.fastg ../megahit.fastg
```

Simple enough, no? Now we can jump right into Bandage by launching it from the command-line:

```console
hutlab_public@biobakery:intermediate_contigs$ cd ../
hutlab_public@biobakery:megahit_finished$ Bandage &
```

Use the *File* -> *Open* dialog menu to find our contig graph file that we just created at `/home/hutlab_public/Tutorials/assembly/output/contigs/megahit_finished/megahit.fastg`

![Bandage Contig Visualization](https://github.com/biobakery/physalia-workshop/raw/master/assets/img/labs/lab_14_bandage_megahit.png)

***
**Exercise #5**: Explore our contigs in de Bruijn graph format and see if you can identify any contigs that could potentially be corrected to account for repeats or sequencing errors.
***

### Annotating Contigs using PROKKA

PROKKA is a pipeline that goes through the complete process of annotating assembled contigs. Recall the following image from the lecture describing the steps in PROKKA and all its intermediate outputs:

![PROKKA Analysis Overview](https://github.com/biobakery/physalia-workshop/raw/master/assets/img/labs/lab_14_prokka_overview.png)

Let's get started with PROKKA to annotate our contigs. We can begin by looking at all the options that PROKKA presents us with (as usual):

```console
hutlab_public@biobakery:megahit_finished$ prokka --help
Name:
  Prokka 1.13 by Torsten Seemann <torsten.seemann@gmail.com>
Synopsis:
  rapid bacterial genome annotation
Usage:
  prokka [options] <contigs.fasta>
General:
  --help            This help
  --version         Print version and exit
  --docs            Show full manual/documentation
  --citation        Print citation for referencing Prokka
  --quiet           No screen output (default OFF)
  --debug           Debug mode: keep all temporary files (default OFF)
Setup:
  --listdb          List all configured databases
  --setupdb         Index all installed databases
  --cleandb         Remove all database indices
  --depends         List all software dependencies
  Outputs:
  --outdir [X]      Output folder [auto] (default '')
  --force           Force overwriting existing output folder (default OFF)
  --prefix [X]      Filename output prefix [auto] (default '')
  --addgenes        Add 'gene' features for each 'CDS' feature (default OFF)
  --addmrna         Add 'mRNA' features for each 'CDS' feature (default OFF)
  --locustag [X]    Locus tag prefix [auto] (default '')
  --increment [N]   Locus tag counter increment (default '1')
  --gffver [N]      GFF version (default '3')
  --compliant       Force Genbank/ENA/DDJB compliance: --addgenes --mincontiglen 200 --centre XXX (default OFF)
  --centre [X]      Sequencing centre ID. (default '')
  --accver [N]      Version to put in Genbank file (default '1')
 ...
 Annotations:
  --kingdom [X]     Annotation mode: Archaea|Bacteria|Mitochondria|Viruses (default 'Bacteria')
  --gcode [N]       Genetic code / Translation table (set if --kingdom is set) (default '0')
  --gram [X]        Gram: -/neg +/pos (default '')
  --usegenus        Use genus-specific BLAST databases (needs --genus) (default OFF)
  --proteins [X]    FASTA or GBK file to use as 1st priority (default '')
  --hmms [X]        Trusted HMM to first annotate from (default '')
  --metagenome      Improve gene predictions for highly fragmented genomes (default OFF)
  --rawproduct      Do not clean up /product annotation (default OFF)
  --cdsrnaolap      Allow [tr]RNA to overlap CDS (default OFF)
```

For our annotation run we'll want to make use of the `--outdir` option (save our annotations to a directory called `prokka`) and the `--prefix` option to prefix all our output files with the prefix `megahit_`. 

Also take note of some of the annotation options available. We'll want to make use of the `--metagenome` option since we are dealing with metagenomic data.

#### Running PROKKA
We can take a peek at the databases installed by PROKKA using the `--listdb` command:

```console
hutlab_public@biobakery:~/Tutorials/assembly/$ prokka --listdb
[15:14:09] Looking for databases in: /home/hutlab_public/.linuxbrew/Cellar/prokka/1.13/bin/../db
[15:14:09] * Kingdoms: Archaea Bacteria Mitochondria Viruses
[15:14:09] * Genera: Enterococcus Escherichia Staphylococcus
[15:14:09] * HMMs: HAMAP
[15:14:09] * CMs: Bacteria Viruses
```

If we were to desire we could add to these core databases as described [here](https://github.com/tseemann/prokka#databases) on the PROKKA website.

Now let's get a PROKKA annotation run going. Remember to make use of the `--outdir`, `--metagenome`, and `--prefix` options when annotating our metagenomic contigs.

***
**Exercise #6**: Start a PROKKA annotation run with our assembled contigs. Use the contigs file at:  

`/home/hutlab_public/Tutorials/assembly/output/contigs/megahit_finished/final.contigs.fa`

```console
megahit_finished$ prokka --outdir prokka --prefix megahit_ --metagenome final.contigs.fa
```

**Questions**:  

* Take a look at the megahit.txt file, how well did we manage to annotate our contigs?
* Take a look at the megahit.faa file, are there any trends in the genes predicted?
* For the megahit.faa file, how many genes are hypothetical proteins?
***