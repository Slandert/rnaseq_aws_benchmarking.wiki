This dataset was set up for RNA-seq benchmarking by Rafael Irizarry's group at Harvard.

http://rafalab.rc.fas.harvard.edu/rnaseqcomp/pages/detail.html

30 samples were taken from the Geuvadis project in two batches of 15 (7 from one center, 8 from another).  Polyester was used to synthesize reads for differential expression between the two groups of 2,424 transcripts on chromosome 2 (effectively making each of them 15 replicates from two distinct samples).
 
[Metadata for the 30 samples](http://rafalab.rc.fas.harvard.edu/rnaseqcomp/simulation/simulationsamp.csv)

## Download FASTA files:

    for i in {1..30};
    do
    wget http://rafalab.rc.fas.harvard.edu/rnaseqcomp/simulation/ORIGINAL_READS/sample_${i}_1.fasta.gz
    wget http://rafalab.rc.fas.harvard.edu/rnaseqcomp/simulation/ORIGINAL_READS/sample_${i}_2.fasta.gz
    done