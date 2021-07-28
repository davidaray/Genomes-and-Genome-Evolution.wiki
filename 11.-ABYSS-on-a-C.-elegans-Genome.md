Even the smallest genomes of eukaryotes are substantially larger and more complex than most bacterial genomes. This requires more data and more computing power. In fact, my attempts to assemble the relatively simple data set you’ll be using failed on Quanah for lack of memory resources. Each node on Quanah only has 192 Gb of RAM. Fortunately, I have my own nodes, most of them have a minimum of 256 Gb RAM and up to 512 Gb RAM. Those nodes are older and slower but they still work. You won't need them for this assembly because the _C. elegans_ genome is relatively small for a eukaryote. But, if you ever do, let me know and I can arrange access.

## RUNNING THE C. ELEGANS ASSEMBLY

The command line is a little more complicated for a more complex set of data because we now have multiple short read libraries and we also need to use additional computational resources. This run will also take a substantial amount of time compared to previous exercises. Indeed, it’s unlikely to finish in a few hours. So, you’re going to take advantage of the queue to get this and several other assemblies complete. 

Enter the following to get the appropriate qsub script for this work.

`mkdir /lustre/scratch/<eraider>/gge2021/abyss/celegans`

`cd /lustre/scratch/<eraider>/gge2021/abyss/celegans`

`cp /lustre/scratch/daray/gge2021/abyss/celegans/abyss.celegans.k36.sh .`

View the new script using any of the methods we've been over. 

```

#The next two lines activate my conda unicycler environment
. ~/conda/etc/profile.d/conda.sh
conda activate unicycler

#Assign a value to the k-mer size
k=36


#Define your working directory name
WORKDIR="celegans-k"$k

#Go to your abyss directory, which should already have been created
cd /lustre/scratch/daray/gge2021/abyss/celegans

#Identify your data directory, which should already have been created. DATA is now a variable that can be used to signal this directory rather than typing the path over and over.
DATA=/lustre/scratch/daray/gge2021/data/celegans

#Create your working directory
mkdir $WORKDIR
#Go to your working directory
cd $WORKDIR

###Line-by-line explanation of the next command
#Run abyss-pe with a k-mer size of 'k' and using 36 processors.
#Output data should be placed in a directory called 'cehybridk'<kmersize>
#Use two paired end libraries, a and b.
#Use two long read libraries, a and b.
#Define paired end library a, pea, and give the location of the files.
#Define paired end library b, peb, and give the location of the files.
#Define long read library a, longa, and give the location of the files.
#Define long read library b, longb, and give the location of teh files.
abyss-pe k=$k np=36 name="cehybridk"$k \
        lib='pea peb' \
        long='longa longb' \
        pea="$DATA/H9_S5_L001_R1_001.fastq.gz
        $DATA/H9_S5_L001_R2_001.fastq.gz" \
        peb="$DATA/N2_A15_USD16081291_HG2G3ALXX_L8_1.fastq.gz
        $DATA/N2_A15_USD16081291_HG2G3ALXX_L8_2.fastq.gz" \
        longa="$DATA/nanopore_him9.tar.gz" \
        longb="$DATA/nanopore_N2.tar.gz"
```

They’re basically the same as when you ran the bacterial genome assembly but notice the addition of ‘np’, telling the system how many processors to use. Also notice that there are two sets of long reads being used and two sets of paired-end reads being used. You'll also note that I assigned two directories to variables near the top of the script, `DATA` and `WORKDIR`, and one numerical variable to `k `. You define them like this but if you want the computer to interpret them as what you defined, you need to add the `$ `in front of them. In other words:

|What you type | What the computer sees |
| --- | --- |
| k | k |
| $k | 36 |
| DATA | DATA |
| $DATA | /lustre/work/daray/gge2021/data/celegans |
| WORKDIR | WORKDIR |
| $WORKDIR | celegans-k36 |
	
Submit the job to the queue after making the necessary alteration to the paths and keep track so that you know when it's done. 

## FOR YOU TO DO

Keep in mind that these genome assemblies will take a while. It took under an hour to assemble the _H. pylori_ genome but this is a much more complex genome with a LOT more data. These genome assemblies will take a while. Everything associated with this exercise will take longer. Budget your time accordingly.

1. Modify the script to have it generate assemblies using k-mers of 56 and 96. Run those assemblies. Upload those scripts to Blackboard under **Assignment 6 - Celegans**

2. After the assemblies are complete, copy this script from my directory to yours `/lustre/scratch/daray/gge2021/abyss/celegans/quast_celegans_abyss.sh`. Modify it to work for you and to compare the three genome assemblies you generated here to the reference indicated in the script. Next, annotate the script, using comments, `#`, to indicate what is happening on each line. An example of the annotations is provided in the block above. Upload your script to Blackboard. 

3. Use previously learned skills to determine which is the ‘best’ assembly and then explain why you came to that conclusion

4. Finally, which of these assemblies is 'best' if you only consider the genome size estimate obtained from the previous exercise (05)? 




