[Flye](https://github.com/fenderglass/Flye) is a de novo assembler for single molecule sequencing reads, such as those produced by PacBio and Oxford Nanopore Technologies. It is designed for a wide range of datasets, from small bacterial projects to large mammalian-scale assemblies. The package represents a complete pipeline: it takes raw PacBio or Nanopore reads as input and outputs polished contigs. Note that last part. Assuming you have high enough coverage, it polishes the assembly for you using the assumption that errors in the reads are random and not systematic. 

## INSTALLING FLYE

To install the software, you’ll need to do the following.

Log in and get an interactive session so that you’re not working on the head node.

`interactive -p nocona`

Normally, I would recommend you install flye in a new conda environment but the conda package installation wasn't working when I wrote this. So, we're going to do it a different way, using github and installing into your home directory.

`cd ~`

`git clone https://github.com/fenderglass/Flye`

`cd Flye`

`make`

At this point, the file you invoke to use Flye should be ~/Flye/bin/flye. To use that file, the easiest thing to do is to get it into your path whenever you want to use it:

`export PATH=$PATH:~/Flye/bin`

For this exercise we will be doing yet another assembly on the _Drosophila mauritiana_ data from exercise 7. 

By now, you should have enough experience looking at scripts for submission to the queue that you could write your own. So, that's your task.

## FOR YOU TO DO

**Assignment 14 - Flye assembly**

1. Write a submission script to run Flye on the same _D. mauritiana_ long read data we used for the Canu assembly. It should run using 36 processors on quanah and two polishing iterations. You can read the documentation for Flye to get hints but the basic command will be along these lines:

`flye --nano-raw <reads1.fastq reads2.fastq …> --genome-size <int> --out-dir <path/to/output/dir> --threads <int>`

2. Run the assembly in a 'flye' folder in your gge2021 directory, ```/lustre/scratch/<eraider>/gge2021/flye```, so that I can find the `assembly.fa` file. 

3. Using the benchmarking information in the flye documentation, predict how long it will take the assembly to complete.

4. Using the timestamps on the .e file from your submission and the assembly.fa, determine how long the assembly actually took. Explain any differences you notice.

## MORE ON ASSESSING ASSEMBLIES: BUSCO

One of the things many researchers are interested in is the coding sequences. Thus, one measure of the quality of an assembly is whether most coding genes are actually present. Some might say this is an even better way to assess an assembly than N50. For example, you could get a very high N50 but all the contigs are out of order and the coding regions were all mixed up. This happens. The paper listed [here](https://www.nature.com/articles/s41559-018-0476-8) from a colleague was delayed significantly because of just this problem. That problem was recognized because of the tool we'll be using, [BUSCO](https://busco.ezlab.org/), Benchmarking Universal Single-Copy Orthologs. The name is the description. This tool will assess the presence of the most common single-copy genes that organisms in a given clade typically have. Databases exist for your clade of interest. For us, because we're assessing an insect genome assembly, we will use the settings for Arthopoda.

To install and activate (note that I'm combining several conda commands here to accomplish the same thing as usual but in a single line):

`conda create -n busco -c bioconda -c conda-forge busco=5.2.2 python=3.7`

`conda activate busco`

I've created a busco.sh script for you to use but, depending on how you structured your directories for this part of the class, you will likely need to modify it. I would like you to run it on both the canu-based and flye-based assemblies. Technically, you can run busco pretty quickly on these assemblies  using a terminal but I wouldn't recommend getting into that habit. The larger the genome, the longer it takes and using qsub scripts is the way to go most of the time. 

The script is located at /lustre/scratch/daray/gge2021/bin/busco_gge2021.sh. 

5. Create an appropriate directory for your your analyses in the gge2021 directory. Copy and modify the script as appropriate and then run your script to completion. Upload your working script to **Assignment 14 - Flye assembly**.  

6. You will get a text file for each run. Compare the two and interpret the results. Which one is the better assembly from a busco perspective?

