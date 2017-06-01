

# STAR:

## Index:
After you have downloaded and installed STAR, downloaded and combined the genome fasta files, and downloaded and gunzipped the paired GTF file, you're ready to create an index to align reads to.

    cd ~
    mkdir star-index

    STAR --runThreadN 8 --runMode genomeGenerate --genomeDir star-index/ --genomeFastaFiles genome/GRCh38_r88.all.fa /       
    --sjdbGTFfile gtf/Homo_sapiens.GRCh38.88.gtf.gz --sjdbOverhang 100

Parameters:  
--runThreadN : number of threads to use.  
--runMode : genomeGenerate is the index generation mode.  
--genomeDir: output directory.  Dobin recommends that this be empty.  
--genomeFastaFiles: directory of the combined .fa file created earlier.  
--sjdbGTFfile: address of the matching, gunzipped gtf file  
--sjdbOverhang: The maximum acceptable overhang for spliced reads.  

This command took 2 hours for my instance to run.  Delightfully, if there's a problem, it may crash very late in this time period and force you to start over.

 ## Alignment:
Bash script STAR_align_reads.sh:
  
    #!/bin/bash   
    for i in {13..30};  
    do  
    cd sample_${i}  
    STAR --genomeDir ../../star-index/ --readFilesIn sample_${i}_1.fasta sample_${i}_2.fasta --runThreadN 12 --quantMode   
    TranscriptomeSAM  
    cd ..  
    done  

Parameters:  
--genomeDir : Index directory.  
--readFilesIn : Address of paired fasta files (paired-end).  
--runThreadN : number of threads.  
--quantMode : TranscriptomeSAM specifies that we want, in addition to the default gene-level output, transcript-level output.

# Kallisto:

 ## Index:

 ## Pseudoalignment:

Bash script kallisto_quant.sh:

    #!/bin/bash   
    for i in {1..30};
    do

    mkdir sample${i}-quant

    kallisto quant -t 12 -i Homo_sapiens.GRCh38.88.cdna.kallisto.idx -o sample${i}-quant 
    ../data/sample_${i}/sample_${i}_1.fasta ../data/sample_${i}/sample_${i}_2.fasta

    done

Parameters:  
-t : Threads to use.  
-i : Kallisto index.  
-o : Output address.  

 # Salmon

  ## Index:  

  ## Lightweight Alignment:  
    #!/bin/bash
    for fn in data/sample_{1..30};
    do
    samp=`basename ${fn}`
    echo "Processing sample ${samp}"

    salmon quant -i Homo_sapiens.GRCh37.75_quasi_index/ -l IU -1 data/${samp}_1.fasta.gz -2 data/${samp}_2.fasta.gz -p 8 -
    o quants/


    done