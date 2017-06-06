## Matching units

There are now several options for units to compare RNA expression.

### Raw counts
Pretty self-descriptive.  Counts are the raw output of aligners and indicate the number of reads that aligned to a specific transcript in a specific sample.  

Counts are useless for direct comparison of target expression between samples or even between genes because they are not normalized to effective length or overall sample expression.  

However, raw counts are the required input of several count-based statistical methods such as DESeq2 and edgeR, which have their own normalization and cannot handle FPKM/RPKM/TPM/TMM.

Counts:    
     Gene A  Gene B  Gene C    
S1      300       3       3     
S2        6      12      12  

-S1 expresses 100x as much Gene A as Gene B!  We don't know this, because Gene A might be 1000x the length of Gene B.
-S1 expresses 50x as much Gene A as S2!  We don't know this either, because maybe S1 was a higher-quality sample that we obtained 50x as many overall reads from.  

### RPKM/FPKM

Reads/Fragments Per Kilobase Million.  These are effectively the same thing, but RPKM is used for single-end sequencing and FPKM for paired-end, a "fragment" being either a pair of reads or a single read whose partner did not map.

To calculate RPKM/FPKM:
1.  RPM = Read count for a transcript / (total reads in a sample / 1,000,000)  
2.  RPKM = RPM / kilobase length of the transcript  

Although RPKM/FPKM is normalized, it should still not be used for inter-sample comparisons, because it can (and will) have different sums of normalized counts in each sample.  

FPKM:  
     Gene A  Gene B  Gene C  
S1        3       3       3   
S2        6      12      12   

-S1 expresses the same amount of Gene A as Gene B!  _More or less accurate, though whether 3 copies of Gene A and 3 copies of Gene B are functionally the same is another question._  
-S1 expresses half as much Gene A as S2!  _We still don't know this, because as the table shows, the sum of normalized counts in each sample is different._  

In other words, what we really need to compare the expression of a gene across samples is the _proportion_ of reads in the each sample that aligned to that gene (normalized to effective length).  

### TPM  

Transcripts Per Million.  Subtly (but importantly) different from RPKM and FPKM:
1.  RPK = Read count for a transcript / kilobase length of the transcript  
2.  TPM = RPK / (All RPK values in the sample / 1,000,000)

Essentially the same steps, but flipped.

The importance of this is that even though it is normalized, FPKM/RPKM can (and will) have a different sum of normalized reads for each sample, and therefore should not be used for inter-sample comparisons.  

TPM:    
     Gene A  Gene B  Gene C    
S1       10      10      10     
S2        6      12      12  

-S1 expresses 1.66x as much* Gene A as S2! _Accurate, because now what we really have is the proportion of reads in each sample that aligned to Gene A (1/3 in S1, 1/5 in S2).

### TMM




**rnaseqcomp library**

Teng M, Love MI, Davis CA, Djebali S, Dobin A, Graveley BR, Li S, Mason CE, Olson S, Pervouchine D, Sloan CA, Wei X, Zhan L and Irizarry RA (2016). “A benchmark for RNA-seq quantification pipelines.” Genome Biology, 17(1), pp. 74.