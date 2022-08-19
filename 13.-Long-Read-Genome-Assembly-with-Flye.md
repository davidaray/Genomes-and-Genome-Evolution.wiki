[Flye](https://github.com/fenderglass/Flye) is a de novo assembler for single molecule sequencing reads, such as those produced by PacBio and Oxford Nanopore Technologies. It is designed for a wide range of datasets, from small bacterial projects to large mammalian-scale assemblies. The package represents a complete pipeline: it takes raw PacBio or Nanopore reads as input and outputs polished contigs. Note that last part. Assuming you have high enough coverage, it polishes the assembly for you using the assumption that errors in the reads are random and not systematic. 

We're using this package as a comparison to Abyss and will be assembling the same genome using the same data. The difference is in the assembly strategy. Abyss assembles using the short reads, uses those short reads to correct the long reads, and then uses the long reads to assemble the short read contigs into scaffolds. This causes the choice of kmer to have a major impact on the quality of the assembly. Flye works differently. It uses the long reads directly in building the assembly, attempting to polish the final assembly using only that data. Optionally, you can polish the final assembly with the accurate illumina reads afterward. Let's see what differences are apparent. 

## INSTALLING FLYE

To install the software, you’ll need to do the following.

Log in and get an interactive session so that you’re not working on the head node.

`interactive -p nocona`

There are multiple ways to install Flye. The easiest is using conda but if that doesn't work, you can use the github repository as follows:

`cd ~`

`git clone https://github.com/fenderglass/Flye`

`cd Flye`

`make`

At this point, the file you invoke to use Flye should be ~/Flye/bin/flye. To use that file, the easiest thing to do is to get it into your path whenever you want to use it:

`export PATH=$PATH:~/Flye/bin`

For this exercise we will be doing yet another assembly on the _C. elegans_ data from exercise 12. 

By now, you should have enough experience looking at scripts for submission to the queue that you could write your own. So, that's your first task.

## FOR YOU TO DO

**Assignment 14 - Flye assembly**

1. Write a submission script to run Flye on the same _C. elegans_ long read data we used for the Abyss assembly. It should run using 64 processors on nocona and two polishing iterations. You can read the documentation for Flye to get hints but the basic command will be along these lines:

`flye --nano-raw <read files> --genome-size <int> --out-dir <path/to/output/dir> --threads <int>` --genome-size <int>m --iterations <int>

If you want more information on other possible options, check the Flye github page.

2. Run the assembly in a 'flye/celegans' folder in your gge2022 directory, `/lustre/scratch/[eraider]/gge2022/flye/celegans`, so that I can find the `assembly.fa` file. 

3. Using the benchmarking information in the flye documentation, predict how long it will take the assembly to complete.

4. Using the timestamps on the .err file from your submission and the assembly.fa, determine how long the assembly actually took. Explain any differences you notice.

Now, let's compare this assembly to the best one from abyss.



