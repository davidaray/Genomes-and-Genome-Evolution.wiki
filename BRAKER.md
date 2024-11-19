# Genome Annotation with BRAKER

For this work, you will use a different Singularity container that was built by the people who wrote the software you'll use.

## Installation

To keep things organized, go to `/lustre/scratch/[eraider]/gge2024/container/` and download the container with:

```
singularity build braker3.sif docker://teambraker/braker3:latest
```

This will take a while.

Lastly, the files you will use in this exercise are available from this directory. Do this.

```
mkdir -p /lustre/scratch/[eraider]/gge2024/braker
cd /lustre/scratch/[eraider]/gge2024/braker
cp -r /lustre/scratch/frcastel/gge2024/annotation_files .
```

If you `ls` into the directory you just copied, you will notice there are two `fasta` files and two directories.

`GRCh83_chromosome17.fasta` is a 81 Mb file of the chromosome 17 human reference assembly, whereas `filtered_mammalia.fasta` is a filtered version of the largest database of the [Vertebrata dataset](https://bioinf.uni-greifswald.de/bioinf/partitioned_odb11/) from [OrthoDB](https://www.orthodb.org/). This file contains 3,835,124 proteins that we'll use to train the gene models.

What does 'train the gene models' mean? As discussed in class, we use information from genes we already know about to figure out what to look for when searching for genes in a new genome assembly. In fancier language, training gene models using BRAKER involves building statistical representations of gene structures based on known gene data, such as RNA-Seq alignments, protein alignments, or pre-annotated reference genomes. These statistical models are then used to predict genes in the genome of interest. 

## Usage

BRAKER3 runs in different modes. It can make use of the genome alone, genome + proteins, genome + RNA-Seq, or all of them. You can find the details of how each mode works [here](https://github.com/Gaius-Augustus/BRAKER#overview-of-modes-for-running-braker).

### Annotating a genome assembly

As discussed in class, annotating a genome is a complex process that invokes several pieces of software, each one of them with specific tasks. BRAKER3 is a pipeline that automates this process so the code looks as simple as any other you have used during the semester. The script you will use is `braker_human17.sh`, located in `/lustre/scratch/[eraider]/gge2024/annotation_files/scripts/`, and looks like this:

```bash
#!/bin/bash
#SBATCH --job-name=braker17
#SBATCH --output=%x.%j.out
#SBATCH --error=%x.%j.err
#SBATCH --partition=nocona
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=0

# Get the SIF file into the path
BRAKER_SIF=/lustre/scratch/[eraider]/gge2024/container/braker3.sif

# Create the working directory or delete it if it exists
WORKDIR=/lustre/scratch/[eraider]/gge2024/braker
BRAKER_OUT=chr_17

# What do you think the next four lines do and why would they be useful?
if [ -d $BRAKER_OUT ]; then
    rm -r $BRAKER_OUT; else
    mkdir $BRAKER_OUT
fi

# Run singularity
singularity exec -B "$WORKDIR":"$WORKDIR" "$BRAKER_SIF" braker.pl \
    --genome="$WORKDIR"/GRCh83_chromosome17.fasta \
    --prot_seq="$WORKDIR"/filtered_mammalia.fasta \
    --softmasking \
    --workingdir="$WORKDIR"/"$BRAKER_OUT" \
    --threads $SLURM_NTASKS \
    --gff3
```

Simple, right? Let's break it down. It is crucial that you understand what each of the arguments do, and are aware of other available options. You can find a large list of those arguments by running `singularity exec -B "$WORKDIR":"$WORKDIR" "$BRAKER_SIF" braker.pl --help`.

The `INPUT FILE OPTIONS` section contains all arguments related to the data you will give BRAKER3 for genome annotation. The first option is, of course, the genome assembly, which is specified with the `--genome` argument. The `--bam` option can be used if you had BAM files of RNA-Seq alignments, while `--prot_seq` if you have some proteins. The choice of proteins will make a huge impact on annotation. Although BRAKER3 does a fairly good job when using protein evidence of distantly related species, using proteins from closely related ones is generally preferred. The `--hints` argument is utilized when you have preliminary information about the intron structure of the species (or closely related ones), or if a gene model was trained with another software beforehand.

The last arguments for data input are for raw RNA-Seq which are automatically downloaded from the [SRA](https://www.ncbi.nlm.nih.gov/sra). I encountered some problems with those flags when I tried to use them, so we will not cover it in class.

The other sections of the help page contain arguments related to how you want the algorithm to behave. I reccommend you have a close look at all of them, especially if you are performing a genome annotation in non-model organisms. The arguments we are using from all of those options are `--softmasking` which indicates to the gene finders that we have marked repetitive regions in the DNA with lowercase letters (a,t,c,g); `--threads` to speed up the process using all cores available. I use `$SLURM_NTASKS` there because it takes the number that we provide in `#SBATCH --ntasks=36` and uses all those processors by default. Finally, `--gff3` is a personal preference to get a `GFF3` besides the `GTF` file that BRAKER3 gives as default. For me, it is more convenient to transform GFF3 files into various formats and extract relevant information.

This example took around 7 hours to complete, so make sure you start working on it soon! Imagine how long it would take for a full mammalian genome if it takes this long for a single, relatively small chromosome.

If you are wondering whether or not BRAKER3 completed its job succesfully, besides the `braker.gtf`, `braker.aa` and `braker.codingseq` files you will find in your directory, you can also open the `err` file and will notice in the last lines the following:

```
[Wed Nov 22 05:57:01 2023] Finished spliced alignment
[Wed Nov 22 05:57:02 2023] Flagging top chains
[Wed Nov 22 05:57:03 2023] Processing the output
[Wed Nov 22 05:57:07 2023] Output processed
[Wed Nov 22 05:57:07 2023] ProtHint finished.
```
## For you to do

Once the genome annotation has completed, use the skills you have acquired in this course to answer the questions below. All these questions can be answered with the commands you have learned in this course. If you need a refresher, go to [Tutorial 1, Logging In to HPCC and an Intro to Bash and Linux Navigation](https://github.com/davidaray/Genomes-and-Genome-Evolution/wiki/01.-Logging-In-to-HPCC-and-an-Intro-to-Bash-and-Linux-Navigation).

1. How many genes were annotated in the human reference assembly of chromosome 17?

2. Based on your answer to the previous question, what is the gene density of this scaffold? That is, gene number/genome size. In this case, this scaffold is 83,257,441 bp long. Use some googling to figure out what the gene density of human chromosome 1 is. How do the two chromosomes compare in this regard?

3. Are all of them protein coding genes? You can compare the braker.aa and braker.gff3 files to answer this question. Explain the rationale behind your yes or no answer.

4. Because of time limits we can't work on the complex tasks associated with functional annotation of the genes, but you can still get an idea of what the annotated genes may do by comparing to known genes. Use the `braker.aa` file and randomly pick a protein sequence (DO NOT use any of the first few first genes listed, explore the file a bit more. Maybe go in a few hundred or a few thousand lines). You can use [BLASTp](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE=Proteins) to search for homologous proteins in human and other organisms. Use the default parameters for the BLAST search, so just copy the protein sequence and let the web-tool do its work. From our experience, though, it's better to use the [InterProScan](https://www.ebi.ac.uk/interpro/search/sequence/) tool to search for protein domains. Use the same protein you used for the BLAST search and compare both results. If you were to report this gene in a paper, what would you say about it? How many exons and introns does it have? What's the length of that gene? What's its most likely function? Please attach a screenshot of the NCBI and InterPro searches, and anything else you used to come up with your answer, including the name of the gene and the position of the genome it is located in.

5. The tasks you completed using braker trained the software only on protein data. In an earlier run, we also included known transcripts from human. The results of that analysis are included in Copy the files I obtained from the genome annotation using proteins and RNA-Seq data, and answer the same questions as in 1 and 2. You can get these files with: `cp /lustre/work/frcastel/software/braker/myo_myo_rna/braker_rna.* .`. Are the annotations derived from the combination of genome and proteins comparable to those resulting from the combination of genome, proteins, and RNA-Seq data? Which of both would you trust more? Why?

##  Sources and further reading

Understanding what is happening behind the scenes is fundamental to get the big picture of genome annotation. I highly recommend you read the [BRAKER3 paper](https://www.biorxiv.org/content/10.1101/2023.06.10.544449v3) to get a better grasp of the process. You should also read the [BRAKER3 GitHub repository](https://github.com/Gaius-Augustus/BRAKER#f19) to familiarize a lot more with its utilities. Even better, [here's a great lecture]((https://www.youtube.com/watch?v=UXTkJ4mUkyg&t=2967s&ab_channel=BiodiversityGenomicsAcademy)) by one the authors of BRAKER3, in which most of the details of their software are covered. Additionally, [this page](https://gatech-genemark.github.io/GeneMark-E-Docs/#/) has tons of information and details about how to prepare protein evidence, how to evaluate the annotation, and much more that we couldn't cover in class.

Eventhough the gene training is done automatically by BRAKER3, you can get a lot more control of the process if you run it using [Augustus](https://bioinf.uni-greifswald.de/augustus/) first, you can venture yourself in trying to get some evidence *a priori*, to incorporate into BRAKER3 later on. [This tutorial](https://vcru.wisc.edu/simonlab/bioinformatics/programs/augustus/docs/tutorial2015/training.html) is straightforward, although it won't show you how to install it, and that can be a long process most of the times. You can read the [AUGUSTUS paper](https://academic.oup.com/bioinformatics/article/26/8/1129/193348) and the [GitHub repository](https://github.com/Gaius-Augustus/Augustus).