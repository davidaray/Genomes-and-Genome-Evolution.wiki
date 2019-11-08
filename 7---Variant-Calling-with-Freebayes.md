Just assembling a genome is great but in reality just having a genome is not particularly. some of the utility of having a genome assembly comes in annotating the genes and other structural features but one thing evolutionary and functional biologist are interested in is what makes one genome different from others and how those differences manifest. One of the main principles of evolutionary theory is that all the action is happening in the variation among organisms, especially the variation among organisms within a species or population. For this exercise, you will learn a simple pipeline to call variant alleles in single individual. This could be expanded to multiple individuals but that’s for a later date (if we have time). 

#------------------------------------------------------------------------------#

# SETTING UP

#------------------------------------------------------------------------------# 

You’ll need to have some software in your path. Add these lines to your .bashrc. BE CAREFUL!

`export PATH=$PATH:/lustre/work/daray/software/freebayes/bin`

`export PATH=$PATH:/lustre/work/daray/software/vcftools/bin`

`export PATH=$PATH:/lustre/work/daray/software/vcflib/bin`

`export PATH=$PATH:/lustre/work/daray/software/gatk-4.1.2.0`

`export PATH=$PATH:/lustre/work/daray/software/picard-tools-2.15.0/`

Get your data and put it where it’s needed.

`cd /lustre/work/<eraider>`

`cp -r /lustre/work/daray/variants`

Now, let’s get to work.

Even though this is a relatively simple analysis using a limited data set, it never hurts to have plenty of computing power.

`qlogin -P quanah -q omni -pe sm 36`

There are a couple of software packages installed as modules that you’ll need.

`module load intel bowtie2 samtools bwa`

#------------------------------------------------------------------------------#

# A PIPELINE FOR CALLING VARIANTS

#------------------------------------------------------------------------------# 

The first step to any variant calling pipeline is to map your reads to the genome. In this case, we’re only going to map a small set of reads to a small part of the human genome. Specifically, we have a set of reads that map to a subregion of chromosome 22. If you look in your variants directory, you should see a .fa file of chromosome 22 and a sample directory with two sets of reads in it.

Step 1 - map the reads to the genome/genome region

There are several packages for mapping reads to genomes but the major ones are samtools, bwa, and bowtie2. We will run both during this exercise.

`module load intel bowtie2 samtools`

`mkdir bowtie2`

`cd bowtie2`

`ln -s ../data/chr22.fa	#Makes a copy in your working directory`

`bowtie2-build chr22.fa chr22 #Indexes the genome`

`bowtie2 -x chr22 -p 36 -1 ../data/sample/pair.1.fq -2 ../data/sample/pair.2.fq | samtools view -Sb >bowtie_chr22.bam /dev/fd/0 `

That last command Will map both sets of reads to chr22 using 36 processors then convert that output to .bam format, which is a binary version of the .sam format (higher compression).

While you wait and using what you've learned so far, figure out how many reads were in the raw data files?

When the mapping is done, you'll get some screen output. 

How many reads didn’t align to the chromosome at all?

What might explain these unmapped reads?

Let’s familiarize yourself with sam/bam format.

`samtools view bowtie_chr22.bam | head `

Identify all of the header values for the first 10 reads and determine what they mean using http://samtools.github.io/hts-specs/SAMv1.pdf

Using https://broadinstitute.github.io/picard/explain-flags.html, determine how many of those first 10 reads mapped to the reverse strand of the reference sequence.

Step 2 – Sort the .bam file using samtools.

`samtools sort -o bowtie_chr22_sort.bam -@ 36 bowtie_chr22.bam`

Use this page (http://www.htslib.org/doc/samtools.html) to determine what each option does. What is the sorting criterion for this step? What other criteria are possible?

Create an index for bam.

`samtools index bowtie_chr22_sort.bam`

Step 3 - Call variants using Freebayes (https://github.com/ekg/freebayes). 

We could also use GATK (https://software.broadinstitute.org/gatk/), another popular package. However, GATK rather complicated to use and tends to involve much more pre-processing. It’s also thought to be a bit more accurate. We’re going to start with Freebayes. Freebayes is a Bayesian variant caller .

From the freebayes site:

>_freebayes _is a Bayesian genetic variant detector designed to find small polymorphisms, specifically SNPs (single-nucleotide polymorphisms), indels (insertions and deletions), MNPs (multi-nucleotide polymorphisms), and complex events (composite insertion and substitution events) smaller than the length of a short-read sequencing alignment.

>_freebayes _is haplotype-based, in the sense that it calls variants based on the literal sequences of reads aligned to a particular target, not their precise alignment. This model is a straightforward generalization of previous ones (e.g. PolyBayes, samtools, GATK) which detect or report variants based on alignments. This method avoids one of the core problems with alignment-based variant detection--- that identical sequences may have multiple possible alignments:

For demonstration purposes, we're going to time how long this process takes. 

`time freebayes -f chr22.fa bowtie_chr22_sort.bam > bowtie_chr22_calls.vcf`

How long did this process take?

You could reduce time if you know a particular region where the reads should map. Of course, to do that you’d have to figure out where the reads are mapping in the genome or region of the genome, Here’s how you can do that for this data.
This step will allow you to look at the first few mapped reads 

`samtools view bowtie_chr22_sort.bam | awk '{print }' | head`

`samtools view bowtie_chr22_sort.bam | awk ' > 0 {print }' | tail`

The first command simply gets the fourth column of all of the .bam headers and, because they’re sorted based on coordinates, will give you the lower bound of mapped reads. The second command has an extra step. Try running it without the “$4 > 0” part and see what you get. Use some simple command line tools and your knowledge of mapping to figure out what these lines represent and tell me why that step is necessary.

Using the information from your efforts above, you can now restrict your analysis to a region of about 45 Mb of the entire chromosome. 

`time freebayes -f chr22.fa -r chr22:10536000-50806000 bowtie_chr22_sort.bam > bowtie_large_region_calls.vcf`

You’ll notice that it didn’t make much difference in this case. Use the unix command wc -m to find out why. 

Try this, reducing the mappable region to only ~10.3 Mb:

`time freebayes -f chr22.fa -r chr22:10536000-20806000 bowtie_chr22_sort.bam >bowtie_small_region_calls.vcf`

How long did it take? Now imagine if you were working with the whole human genome but still only wanted to map to just this one section of chromosome 22 (chr22:10536000-20806000). Use the interwebs to find out what fraction of the human genome chromosome 22 represents and extrapolate to how long it would take to map our reads to the entire genome, only to determine that they mapped to only a single small region.

Step 4 – Identifying the variants called.

Take a look at the output file that’s in .vcf format.

`less -S bowtie_chr22_calls.vcf`

There is a header:

>##fileformat=VCFv4.2

>##fileDate=20190730

>##source=freeBayes v1.1.0-54-g49413aa

>##reference=chr22.fa

>##contig=<ID=chr22,length=50818468>

>##phasing=none

>##commandline="freebayes -f chr22.fa -r chr22:10536000-50806000 sample_sort.bam"

>##INFO=<ID=NS,Number=1,Type=Integer,Description="Number of samples with data">

>##INFO=<ID=DP,Number=1,Type=Integer,Description="Total read depth at the locus">

>...

Followed by the actual calls:

>...
>#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	unknown
>chr22	10587558	.	A	C	3.80278	.	AB=0;ABP=0;AC=2;AF=1;AN=2;AO=2;CIGAR=1X;DP=2;DPB=2;DPRA=0;EPP=7.35324;EPPR=0;GTI=0;LEN=1;MEANALT=1;MQM=13;MQMR=0;NS=1;NUMALT=1;ODDS=0.33611;PAIRED=1;PAIREDR=0;PAO=0;PQA=0;PQR=0;PRO=0;QA=45;QR=0;RO=0;RPL=2;RPP=7.35324;RPPR=0;RPR=0;RUN=1;SAF=2;SAP=7.35324;SAR=0;SRF=0;SRP=0;SRR=0;TYPE=snp	GT:DP:AD:RO:QR:AO:QA:GL	1/1:2:0,2:0:0:2:45:-1.95215,-0.60206,0
>chr22	10587575	.	A	G	3.01745	.	AB=0;ABP=0;AC=2;AF=1;AN=2;AO=2;CIGAR=1X;DP=2;DPB=2;DPRA=0;EPP=7.35324;EPPR=0;GTI=0;LEN=1;MEANALT=1;MQM=13;MQMR=0;NS=1;NUMALT=1;ODDS=0.00266737;PAIRED=1;PAIREDR=0;PAO=0;PQA=0;PQR=0;PRO=0;QA=40;QR=0;RO=0;RPL=2;RPP=7.35324;RPPR=0;RPR=0;RUN=1;SAF=2;SAP=7.35324;SAR=0;SRF=0;SRP=0;SRR=0;TYPE=snp	GT:DP:AD:RO:QR:AO:QA:GL	1/1:2:0,2:0:0:2:40:-1.80734,-0.60206,0
>chr22	10587605	.	G	A	0.000192697	.	AB=0;ABP=0;AC=0;AF=0;AN=2;AO=2;CIGAR=1X;DP=5;DPB=5;DPRA=0;EPP=3.0103;EPPR=3.73412;GTI=0;LEN=1;MEANALT=1;MQM=2.5;MQMR=24;NS=1;NUMALT=1;ODDS=10.5428;PAIRED=1;PAIREDR=1;PAO=0;PQA=0;PQR=0;PRO=0;QA=41;QR=69;RO=3;RPL=1;RPP=3.0103;RPPR=3.73412;RPR=1;RUN=1;SAF=2;SAP=7.35324;SAR=0;SRF=3;SRP=9.52472;SRR=0;TYPE=snp	GT:DP:AD:RO:QR:AO:QA:GL	0/0:5:3,2:3:69:2:41:0,-1.03576,-5.12957
>…. and so on.

Get some basic stats.

`vcfstats bowtie_chr22_calls.vcf >chr22_stats.txt`

How many SNPS had call qualities better than 20 (considered high quality)?

`vcffilter -f "QUAL > 20" bowtie_chr22_calls.vcf | vcfstats > chr22_stats_gt20.txt`

How many less than 20? 

Create a .vcf file that consists only of the calls that scored 20 or higher. Call it bowtie_chr22_calls_gt20.vcf.

How many of the variant calls with scores higher than 20 were insertions? Deletions?

Use your web browser to go to the Variant Effect Predictor (http://useast.ensembl.org/Tools/VEP). Input your bowtie_chr22_calls_gt20.vcf and determine whether your data includes any nonsense or missense mutations. What proportion of your variants were in indels?




