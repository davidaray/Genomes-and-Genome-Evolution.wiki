Bacterial assemblies are all well and good but many of us are interested in the genomes of eukaryotes. Even the smallest genomes of eukaryotes are substantially larger and more complex than most bacterial genomes. This requires more data and more computing power. In fact, my attempts to assemble the relatively simple data set you’ll be using failed on Quanah for lack of memory resources. Each node on Quanah only has 192 Gb of RAM. Fortunately, I have my own nodes, most of them have a minimum of 256 Gb RAM and up to 512 Gb RAM. Those nodes are older and slower but they still work. 

But before we get to the actual assembly, you need to get some data and I want to demonstrate how we can estimate genome size from k-mer calculations.

#------------------------------------------------------------------------------#

# GETTING SOME EUKARYOTIC DATA

#------------------------------------------------------------------------------# 

We’ll be using data from this publication https://genome.cshlp.org/content/28/2/266.long. In this paper, the authors used a combination of Illumina short read data and Nanopore long read data to generate a highly contiguous _Caenorhabditis elegans_ genome assembly. I’ve downloaded the data but you need get a copy.

`qlogin -pe sm 1 -P quanah -q omni`

`cd /lustre/work/<eraider>`

`cd abyss`

`mkdir -p data/celegans`

`cp /lustre/work/daray/abyss-test/data/celegans/*.gz data/celegans`

Above, I noted that more data is required for eukaryotic genomes. The _C. elegans_ genome is relatively small for a eukarote, only about 100 Mb but that’s still 100 times larger than the bacterial genomes previously assembled by you. Even simple eukaryotic genomes like this one are much more complex than the genomes of any bacterium. They therefore require not a proportional amount of data but much higher sequencing depth to resolve the large numbers of repeats that characterize them. To illustrate this to yourself type the following:

`ls -lhrt /lustre/work/<eraider>/abyss/data/celegans`
`ls -lhrt /lustre/work/<eraider>/unicycler/data/helicobacterpylori`

You’ll notice that the short read data from the ERR… files in _C. elegans_ range from 1.1 to 3.4 Gb. That’s a substantial increase from the largest short read file from _H. pylori_, 187 Mb. 

#------------------------------------------------------------------------------#

# ESTIMATING THE GENOME SIZE

#------------------------------------------------------------------------------# 

Here’s an interesting exercise. One way to evaluate the assembly is to first estimate how big it should be before actually doing any assembling. It’s possible to do that using the raw data via the k-mer distribution. 

The theory is: For a given sequence of length L,  and a k-mer size of k, the total k-mer’s possible (K) will be given by K = (L – k)+1. Given any two values, one can solve for the last.
 
For example, for k=18:

| K| Estimated genome size (L) |
| --- | --- |
| 83 | 100 |
| 983 | 1000 |
| 9983| 10000|
| 99983| 100000 |
|999983|1000000|

So, by counting the number of k-mers in the raw data (and taking into account rates of sequencing errors and levels of coverage), we should be able to estimate the size of the genome being assembled. Further, if we know the size, we should be able to estimate coverage.

The size of k-mers should be large enough allowing the k-mer to map uniquely to the genome (a concept used in designing primer/oligo length for PCR). Too large k-mers leads to overuse of computational resources.

In the first step, k-mer frequency is calculated to determine the coverage of the genome achieved during sequencing. There are software tools like Jellyfish that helps in finding the k-mer frequency. The k-mer frequency follows a pseudo-normal (Poisson) distribution around the mean coverage in histogram of k-mer counts. Once the k-mer frequencies are calculated a histogram is plotted to visualize the distribution and to calculate mean coverage.

![kmerplot1](http://myweb.ttu.edu/daray/Genomes/kmerplot1.png)

The first peak is (in red region) primarily due to rare and random sequencing errors in reads. The values in graph can be trimmed to remove reads with sequencing errors.

![kmerplot2](http://myweb.ttu.edu/daray/Genomes/kmerplot2.png)

With the assumption that k-mers are uniquely mapped to genome, they should be present only once in a genome sequence. So, their frequency will reflect the coverage of the genome.

For calculation purposes we use mean coverage (C) which is 14 in above graph. The area under the curve will represent the total number of k-mers.

So the genome size estimation (N) will be:

N = area under the curve/mean coverage, or

N = K/C

We’ll do this using the following confirming that it works by estimating the size of the _H. pylori_ genome. 

First, install jellyfish. 

`qlogin -q omni -P quanah -pe sm 10`

`cd ~`

`wget https://github.com/gmarcais/Jellyfish/releases/download/v2.3.0/jellyfish-2.3.0.tar.gz`

`tar -xvf jellyfish-2.3.0.tar.gz`

`cd jellyfish-2.3.0`

`./configure –prefix=/home/<eraider>/jellyfish-2.3.0`

`make`

`make install`

`export PATH=$PATH:/home/<eraider>/jellyfish-2.3.0/bin`

`export PATH=$PATH:/home/<eraider>/jellyfish-2.3.0/share/man`

`export PATH=$PATH:/home/<eraider>/jellyfish-2.3.0/lib/pkgconfig`

[Alternatively, if you want to be able to use jellyfish beyond this session, add those last three lines to your .bashrc.]

Now do this:

`mkdir /lustre/work/<eraider>/jellyfish_work`

`cd /lustre/work/<eraider>/jellyfish_work`

`zcat ../unicycler/data/helicobacterpylori/short_reads_1.fastq.gz | jellyfish count -C -m 21 -s 1000000000 -t 10 -o hpshortreads1.jf /dev/fd/0`

A short explanation
-	zcat unzips the data without creating a new file, feeding it directly into the next program in your pipe.
-	-C tells jellyfish to count reads from both strands of DNA
-	-m indicates the kmer size
-	-s is the hash size ( ¯\_(ツ)_/¯ ask a computer scientist, has something to do with memory allocation)
-	-t use X processors/threads
-	-o denote the output file
-	/dev/fd/0 is a way of telling bash to take the output of the first command in your pipe as the input for the second command in your pipe.

Now, create a text file with histogram data.

`jellyfish histo hpshortreads1.jf >hpshortreads1.histo`

Take a look at it. 

`less hpshortreads1.histo`

Here are the first 14 lines:

| Frequency| # k-mers |
| --- | --- |
|1| 4109905|
|2| 115082|
|3| 14611|
|4| 6050|
|5| 3499|
|6| 2321|
|7| 2046|
|8| 1627|
|9| 1227|
|10| 954|
|11| 788|
|12| 595|
|13| 414|
|14| 427|

How do you read this table? Row 1 tells us that there are 4109905 k-mers that occur only once. In other words, there are 4109905 unique k-mers. Row 2 indicates that there are 115082 k-mers that occur twice. And so on.

We'll first do a rough calculation of the genome size using some estimates from the data. Download your .histo file to your local computer and open it in Excel. Highlight the two columns and create a bar graph using the 'Insert' tab. Using Assuming you're working on a real computer (read "Windows machine"), you can right click on the Y-axis values and format the values to logarithmic. The chart will now show two peaks, one at 0 on the X-axis and a second near 90. The trough between them reaches it's lowest point around 30. That that tells us is that the error-ridden reads are the in the 1-30-ish bins and the less error-prone reads are to the right of that. So, we can ignore everything to the left of ~30. 

To calculate the genome size, N = K/C (N = area under the curve/mean coverage), we can multiply the number of times a given k-mer occurs by the number of k-mers in that bin and then sum those values from ~30 to the end of the histogram. If we then divide that number by the coverage, represented approximately by the peak of the curve (90-ish), we should get a reasonable estimate of the genome size. For this example, open the [linked](https://www.dropbox.com/s/uvw554gxuclopub/hpshortreads1.histo.xlsx?dl=0) file.

But, that's just a rough estimate. Use a web browser to open http://qb.cshl.edu/genomescope/. Upload your file to this site and click through to see the results.

![kmerplot3](http://myweb.ttu.edu/daray/Genomes/kmerplot3.png)

Note the estimated coverage and the estimated genome size in the table below the figure. How does that size estimate compare to the ones we calculated when performing the actual assembly? 

Why does this work? Let's use a much simpler example to illustrate. The phi-X174 viral genome is simple and small. It is not repetitive and only 5386 bp long. If you count the 27-mers in that genome and how many times they appear, you will get data that look like this.  

| Frequency| # k-mers |
| --- | --- |
|1| 5360|
|2| 0|
|3| 0|
|4| 0|
|5| 0|
|6| 0|
|7| 0|
... and so on, zeros all the way down.

In other words, every 27-mer in that genome occurs only once. You can just add up the 27-mer frequency (1 x 5360) and get a good idea of the genome size. 

Now, imagine if we doubled the size of that genome by duplicating the entire thing and sticking the two pieces together. The resulting genome would be 10,772 bp long but each 27-mer would now be present twice. 

| Frequency| # k-mers |
| --- | --- |
|1| 0|
|2| 5360|
|3| 0|
|4| 0|
|5| 0|
|6| 0|
|7| 0|
... and so on, zeros all the way down.

It still works. 2 x 5360 = 10,720, a good estimate of the duplicated genome size. As before, all we're doing is finding the peak of the curve and adding the k-mer frequencies (the area under the curve) to determine the likely genome size. 

Now, take one set of paired end reads from the _C. elegans_ data and determine what the likely genome size and coverage is using genomescope.