To introduce you to genome assemblies, we’ll start with simple genomes from bacteria. Unicycler is a relatively user-friendly bacterial genome assembler that we’ll use to demonstrate some basic aspects and complexities of genome assembly. You should take some time to read the documentation for the software while your assemblies are working (https://github.com/rrwick/Unicycler). For now, let’s get it up and running. 

## INSTALLING UNICYCLER 

To install the software, you’ll need to do the following.

Step 1. Log in to quanah and get a qlogin so that you’re not working on the head node

`qlogin -pe sm 1 -P quanah -q omni`

Step 2. Activate conda

`. ~/conda/etc/profile.d/conda.sh`

`conda activate`

Step 3. Create a unicycler environment and then install unicycler

`conda create --name unicycler`

`conda activate unicycler`

`conda install -c bioconda unicycler`

You'll need to say yes to all the dependencies associated with using Unicycler.

In addition, while trying this out for you I noticed two problems with the unicycler conda installation package. One dependency wasn't included and a second was too old.

These two installations will resolve those problems. Make sure to install them while the unicycler environment is active.

`conda update samtools`

Your classmate Alex discovered recently that this didn't work for him. I have no idea why but if it also doesn't work for you, there is a workaround:

`module load intel samtools/1.9` should do the trick.

`conda install -c bioconda bcftools`

Step 4. Assuming no other problems, Unicycler is now set up and ready to run.

## PREPARING YOUR DIRECTORIES

`cd /lustre/scratch/<eraider>`

`mkdir -p gge2020/unicycler`

Down the road, we will also be performing assemblies with Abyss, Canu, and Flye, so go ahead and make them. 

`mkdir gge2020/abyss`

`mkdir gge2020/canu`

`mkdir gge2020/flye`

## RUNNING A BASIC ASSEMBLY

You’ll get started with a simple assembly of _Helicobacter pylori_ using only the lllumina paired end reads. Assuming you’re returning to this after having done something else, it’s necessary to reconstitute the appropriate environment to get this to work. Notice that this time, we’re getting a qlogin with 8 processors. Unicycler’s default is to use 8 processors. So, we need to have them available to us. If you're still working on your previous qlogin, `exit` that and enter a new one.

`qlogin -pe sm 8 -P quanah -q omni`

The following three steps are necessary brcause you exited your previous environment and now need to reactivate your Unicycler conda environment.

`. ~/conda/etc/profile.d/conda.sh`

`conda activate unicycler`

`cd /lustre/scratch/<eraider>/gge2020/unicycler`

The following will start a Unicycler run using paired end data from the data directories you created earlier. It will generate a new directory with the assembly and precursor files in it. The run may take a while. Make sure you don’t close the terminal window while it runs. (Note: you've probably noticed that most commands, you can just copy and paste. This one gives a lot of people trouble so you may want to type it in.)

`unicycler -1 ../data/helicobacterpylori/short_reads_1.fastq.gz -2 ../data/helicobacterpylori/short_reads_2.fastq.gz -o hp_pe_only --keep 3 -t 8`

Notice that we’ve used a single set of paired reads, `-1` & `-2`. Also notice that we've setup a directory were the output will be found, `-o`. There are two other settings. `--keep 3` tells the program to retain all the intermediate files. The default setting is to delete most of them but I want to demonstrate some things with that information. `--vcf` tells the program to generate a variant call file that can be used to identify the location of SNPs and other sequence variants in the genome. 

Let's go into the directory where your assembly will end up. You can't do it right now because there is screen output from Unicycler. The only way to enter that directory would be to stop the run and we don't want to do that. 

So, get another terminal window and, 

`cd /lustre/scratch/<eraider>/gge2020/unicycler/hp_pe_only`

Depending on how quickly you do all of this, there may or many not be many files and/or subdirectories visible.

It would be helpful to read the Unicycler documentation while you wait. https://github.com/rrwick/Unicycler. The run may take up to an hour but probably less. 

#------------------------------------------------------------------------------#

# FOR YOU TO DO

#------------------------------------------------------------------------------# 

Use the information you read in the Unicycler documentation and in the output directory to answer these questions.

1. What relationship do 'tangles' and 'repeats' have with one another in a genome assembly?

2. How does the above question relate to assembly 'graphs'?

3. What is a dead end? How many dead ends are present in a good bacterial assembly? Why?

4. Notice in the long-read-only assembly section of the documentation, there is reference to racon. Based on what we've discussed in class, why is this necessary in this section but not in the Illumina-only assembly section?

5. What is direct long read bridging?

6. Several output files were created for your assembly. Which ones are graphs? 

7. What two factors do you think determine how long the assembly takes to run? In your own words, explain what the influence of these factors might be.

8. For this exercise, did we use long reads, short reads, or both? Explain how you determined your answer.

One of the really good things about Unicycler is the very well-documented unicycler.log file. Look at it whatever way you like but you'll need the run to be complete to answer the last questions.

9. How many kmers were tried in Unicycler's attempt to generate an assembly? What were they and which one was considered the best? Use google to define 'kmer'.

10. Using the log, reiterate the steps that Unicycler took here, using a few words to explain what each step does.

Upload your answers to **Assignment 3.1 - Unicycler** on Blackboard.