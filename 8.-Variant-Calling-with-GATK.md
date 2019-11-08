#------------------------------------------------------------------------------#

# ANOTHER PIPELINE FOR CALLING VARIANTS

#------------------------------------------------------------------------------# 

For the sake of completeness and to demonstrate that there are more ways to do the same thing, let’s run another pipeline using a different mapper and a different variant caller. Remember, you could just as easily use BWA and Freebayes or Bowtie and GATK. 

`mkdir -p /lustre/work/<eraider>/variants/bwa`

`cd bwa`

`ln -s ../data/chr22.fa	`

`bwa index chr22.fa `

`bwa mem -M -R "@RG\tID:GGEClass\tPL:illumine\tPU:Unknown\tLB:lc_paired\tSM:GGEClass" chr22.fa -t 36 ../data/sample/pair.1.fq ../data/sample/pair.2.fq | samtools view -Sb -@ 36 -o bwa_chr22.bam `

We need to sort as was done previously, this time using a module of GATK. 

`gatk SortSam --SORT_ORDER coordinate -I bwa_chr22.bam -O bwa_chr22_sort.bam -MAX_RECORDS_IN_RAM 1000000 -VALIDATION_STRINGENCY LENIENT -CREATE_INDEX TRUE -TMP_DIR tmp`

Now, mark possible PCR duplicates. This is one place where GATK get's a little more thorough (read 'complicated') than freebayes.

`gatk MarkDuplicates -I bwa_chr22_sort.bam -O bwa_chr22_marked.bam -M bwa_chr22_dupMetric.out -REMOVE_DUPLICATES TRUE -MAX_FILE_HANDLES_FOR_READ_ENDS_MAP 1000000 -VALIDATION_STRINGENCY LENIENT -CREATE_INDEX TRUE -ASSUME_SORTED TRUE -TMP_DIR tmp`

Finally, call the variants using a module of GATK, HaplotpyeCaller. However, it never fails that one program likes files to be indexed differently than another, so….

`gatk CreateSequenceDictionary -R chr22.fa`

`samtools faidx chr22.fa`

`gatk HaplotypeCaller -R chr22.fa -I bwa_chr22_marked.bam -O bwa_chr22_marked.vcf`

Just like Freebayes, we can also limit ourselves to mapping only to certain regions.

`gatk HaplotypeCaller -R chr22.fa -I bwa_chr22_marked.bam -O bwa_chr22_marked.vcf -L chr22:10536000-20806000 `

Now, generate the same stats files as you did for the Freebayes output and see if there are any differences. Make note of any you find. 

Do a little online research and see what people are saying about which of the two mappers and callers are better.




