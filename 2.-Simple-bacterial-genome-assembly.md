To introduce you to genome assemblies, we’ll start with simple genomes from bacteria. Unicycler is a relatively user-friendly bacterial genome assembler that we’ll use to demonstrate some basic aspects and complexities of genome assembly. You should take some time to read the documentation for the software while your assemblies are working (https://github.com/rrwick/Unicycler). For now, let’s get it up and running. It can be a little tricky to make it work.

#------------------------------------------------------------------------------#

# INSTALLING UNICYCLER

#------------------------------------------------------------------------------# 

To install the software, you’ll need to do the following.

1) Log in to Quanah and get a qlogin so that you’re not working on the head node

`qlogin -pe sm 1 -P quanah -q omni`

2) Remain in your home directory and install Unicycler. Be aware that I'm not going to have you install most of the packages you will be using. Some of them are a real pain in the butt to get installed. This one, though, is easy and will give you an idea of how installations can be done. There are many, many ways to install on a linux system. This really is just one.

`git clone https://github.com/rrwick/Unicycler.git Unicycler`

`cd Unicycler`

`module load gnu`

`python setup.py install`

3) Unicycler is now set up and ready to run but it requires several other packages (i.e. dependencies). Let’s load those now using module load.

`module load gnu samtools bowtie2 java bcftools/1.9 rmblast`

Finally, a few more dependencies exist that aren’t available as modules, but I’ve installed them and made them available for everyone to use. To make them available to you, you need to add them to your PATH in your .bashrc file.

`nano ~/.bashrc`

Be very careful here, the .bashrc file is critical to functionality. Don’t make any stray changes. Use your down button to go to the end of the file and add the following lines:

`#add paths to Unicycler dependencies.`

`export PATH=$PATH:/lustre/work/daray/software/SPAdes-3.13.1-Linux/bin:$PATH`

`export PATH=$PATH:/lustre/work/daray/software/racon/build/bin:$PATH`

`export PATH=$PATH:/lustre/work/daray/software/pilon:$PATH`

Use `ctrl x` to exit and save the file. Now reload your environment by using `source ~/.bashrc`.

Unicycler should now be ready to use.

#------------------------------------------------------------------------------#

# GETTING SOME TEST DATA

#------------------------------------------------------------------------------# 

We are going to assemble the data from three bacteria, _Helicobacter pylori_, _Streptococcus pyogenes_, and _Neisseria gonorrhoeae_. I’ve identified and downloaded appropriate sequence data for you to use. You will need to copy that data to your own working directory after creating that directory. For this exercise, it’s best to use the larger storage available in your ‘work’ directory. Follow these instructions as closely as possible so that all our efforts are comparable, and I can easily find the files you create if troubleshooting is needed.

The following steps will grab a qlogin, create the necessary directories and copy the data to those directories:

`qlogin -pe sm 1 -P quanah -q omni` 

`cd /lustre/work/<eraider>`

`mkdir unicycler`

`cd unicycler`

`mkdir data`

`cd data`

`cp -r /lustre/work/daray/abyss-test/data .`

#------------------------------------------------------------------------------#

# RUNNING A BASIC ASSEMBLY

#------------------------------------------------------------------------------# 

You’ll get started with a simple assembly of _Helicobacter pylori_ using only the lllumina paired end reads. Assuming you’re returning to this after having done something else, it’s necessary to reconstitute the appropriate environment to get this to work. Notice that this time, we’re getting a qlogin with 8 processors. Unicycler’s default is to use 8 processors. So, we need to have them on hand.

`qlogin -pe sm 8 -P quanah -q omni `

`module load gnu samtools bowtie2 java bcftools/1.9 rmblast` 

`cd /lustre/work/<eraider>/unicycler`

The following will start a Unicycler run using paired end data from the data directories you created earlier. It will generate a new directory with the assembly and precursor files in it. The run may take a while. Make sure you don’t close the terminal window while it runs. 

`unicycler -1 data/helicobacterpylori/short_reads_1.fastq.gz -2 data/helicobacterpylori/short_reads_2.fastq.gz -o hp_pe_only --keep 3 –-vcf`

Notice that we’ve used the paired end short (Illumina) reads and generated an output directory with a descriptive name. There are two other settings. `--keep` tells the program to retain all the intermediate files. The default setting is to delete most of them but I want to demonstrate some things with that information. `--vcf` tells the program to generate a variant call file that can be used to identify the location of SNPs and other sequence variants in the genome. 
It would be helpful to read the Unicycler documentation while you wait. https://github.com/rrwick/Unicycler. It may take up to an hour but probably less.

#------------------------------------------------------------------------------#

# GENERATING BASIC ASSEMBLY STATS

#------------------------------------------------------------------------------# 

To explore the assembly that was generated, we will use a utility from another assembly called Abyss. That’s already installed as a module on HPCC so you only have to load it and its dependencies using:

`module load intel/18.0.3.222 openmpi/1.10.7 abyss bwa samtools`

Information on Abyss is available at https://github.com/bcgsc/abyss. We’ll be using abyss-fac, which will generate assembly contiguity statistics.

After the assembly is complete, cd into the output directory and run abyss-fac to generate an output table. Assuming you haven’t left the `/lustre/work/<eraider>/unicycler` folder, you should be able to just do this:

`cd hp_pe_only`

`abyss-fac assembly.fasta |tee hp_pe_only-stats.tab`

The table will be output to the screen and to a table (.tab file) in that directory.
What do the column headers tell us?

| Category| Description |
| --- | --- |
| n | Total number of sequences |
| n:500 | Number of sequences at least 500 bp |
| L50 | Number of sequences at least the N50 size|
| LG50 | Number of sequences at least the NG50 size |
|NG50|Half the genome is in sequences of the NG50 size or larger|
|min|The size of the smallest sequence|
|N80|At least 80% of the assembly is in sequences of the N80 size or larger|
|N50|At least half the assembly is in sequences of the N50 size or larger|
|N20|At least 20% of the assembly is in sequences of the N20 size or larger|
|E-size	|The sum of the square of the sequence sizes divided by the assembly siz
|max|The size of the largest sequence|
|sum|The sum of the sequence sizes|
|name|The file name of the assembly|

#------------------------------------------------------------------------------#

# FOR YOU TO DO

#------------------------------------------------------------------------------# 

The rest of this is for you to accomplish on your own for discussion in class. Accomplish the following tasks. Also compile your answers to any questions in a Word document. 

1) Complete a second assembly for _H. pylori_ using the paired end reads and adding the low coverage long reads and generate the table of statistics. You will use the -l option as follows:

`unicycler -1 data/helicobacterpylori/short_reads_1.fastq.gz -2 data/helicobacterpylori/short_reads_2.fastq.gz -l data/helicobacterpylori/long_reads_high_depth.fastq.gz -o hp_long_low --keep 3 –-vcf`

Note that the output folder is called ‘hp_long_low’.

2) Complete a third assembly for H. pylori using the paired end reads and adding the high coverage long reads. Generate the statistics. Call the output folder ‘hp_long_high’.

3) Complete all three assemblies for _N. gonorrhoeae_ and _S. pyogenes_. Also generate the contiguity statistics for each.  As appropriate, use the following directory names: ‘ng_pe_only’, ‘sp_pe_only’, ‘ng_long_low’, ‘ng_long_high’, ‘sp_long_low’, ‘sp_long_high’. Be aware that some of these assemblies may take several hours. Keep that in mind when scheduling your work. I will be checking the directories on HPCC when grading the work.

4) Compile a summary table from all the output statistics and answer the following questions:

    a. Generally, how does adding long reads to the assembly impact N50? The number of fragments into which the assembly is divided?

    b. What does it mean that the final _N. gonorrhoeae_ ng_long_high assembly consists of two scaffolds rather than just one?

    c. The paired-end only assemblies all consisted of multiple contigs but varied in number. What do those numbers suggest about the complexity and repetitive content of each genome?

5) The unicycler.log file is particularly useful because it contains excellent documentation. Read it for the hp_pe_only run and answer the following questions:

    a. Examine the unicycler log and find the section about choosing k-mers. For each genome, how many SPAdes assemblies were actually attempted? What were the k-mers for each attempt in each genome? For each genome, what k-mer generated the ‘best’ assembly (the one that was actually used)?

    b. There is a spot in the .log file where you can get a good idea of the insert sizes for the short-read libraries. Find it and tell me the likely maximum and minimum insert sizes for the libraries. What do you estimate to be the probable target insert size? Describe how you think the insert size range determined.

    c. What contigs are not included in the final assembly.fa? 

6) Given its importance to human health, the _H. pylori_ genome has been sequenced many, many times. Investigate how this assembly is different from the reference genome assembly for _H. pylori_. https://www.ncbi.nlm.nih.gov/nuccore/AE000511.1?report=fasta. You may have to click around a bit to find the answers.

    a. How is the reference assembly different from yours with regard to length?

    b. You should immediately see a repeat in the reference genome sequence. If you assume a k-mer of 7. What is the multiplicity of the k-mer ‘TGATTAG’?

    c. Unicycler used a k-mer of 95. Would using that k-mer and using the short-read only approach resolve the (TGATTAG)n region at the start of the genbank version of the genome? You may have to do some fancy manipulations to make this work.
 
    d. Is the (TGATTAG)n repeat region found in our Unicycler (hp_long_high) assembly? If so, where? Can you be confident that this is an accurate reconstruction of the region? Explain. Consider using a DNA sequence editor or manipulator such as BioEdit or https://www.bioinformatics.org/sms2/rev_comp.html to perform reverse complementation as needed and a text editor like notepad++ to do searches.

    e. Answer the same (d) questions using the hp_pe_only version. Does this change your response to question c? If so, why?
7) Perform a blastn (nucleotide blast, https://blast.ncbi.nlm.nih.gov/Blast.cgi) search using the first few thousand bp (I did ~3000) of our hp_long_high version as the query. Does it find similar sequences from the same species? 

8) Download and install the appropriate version of Bandage (https://github.com/rrwick/Bandage/releases/). This package allows you to visualize the assembly graphs. 

    a. Using your text editor or BioEdit, identify the contigs from the hp_pe_only assembly.fasta on which you can find the sequence TGATTAGTGATTAGTGATTAGTGATTAGTGATTAG ((TGATTAG)5, a TGATTAG pentamer). 

    b. Now, open the assembly.gfa file in Bandage and click ‘Draw graph’. 

    c. Locate those same contigs on the graph. Do they overlap? How do they link to one another?

    d. Approximately where are the pentamers located on their contigs?

    e. Why didn’t Unicycler just join them together?

    f. Compare the same region to the hp_long_high assembly.fasta file. Do the flanking sequences to the right and left match?

    g. Open the hp_long_high_assembly.gfa file in Bandage. How does it compare to the assembly.gfa from hp_pe_only?

9) Two final questions. These graphs have no ends. They all circle back on themselves. 

    a. Why is that?

    b. Assuming a perfect human genome assembly visualized using Bandage, how many ends would the graph have?

**Acknowledgements**

Shaun Jackman (https://sjackman.ca/) was helpful in generating this tutorial.

