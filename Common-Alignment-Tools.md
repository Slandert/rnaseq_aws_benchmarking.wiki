 ## STAR 
  [Spliced Transcripts Alignment to a Reference](https://www.ncbi.nlm.nih.gov/pubmed/23104886)

  STAR is a popular, highly-accurate aligner that uses a seed search, clustering, and stitching algorithm.  It is faster than many other aligners, but requires a high amount of memory (~30 GB for a human genome) and storage space.

 ### Installation:
    sudo apt-get update
    sudo apt-get install make
    sudo apt-get install zlib1g-dev

    sudo apt install gcc
    sudo apt install g++

    wget https://github.com/alexdobin/STAR/archive/2.5.3a.tar.gz
    tar -xzf 2.5.3a.tar.gz
    cd STAR-2.5.3a/source

    make
    export PATH=$PATH:~/STAR-2.5.3a/source

## HISAT2
   [graph-based alignment of next generation sequencing reads to a population of genomes](https://ccb.jhu.edu/software/hisat2/index.shtml)
    
  HISAT2 is a splice-aware aligner developed by the same group as Tophat2 that provides the same functionality, better 
  (according the authors).

    wget ftp://ftp.ccb.jhu.edu/pub/infphilo/hisat2/downloads/hisat2-2.1.0-Linux_x86_64.zip
    unzip hisat2-2.1.0-Linux_x86_64.zip

## RSEM
   [RNA-Seq by Expectation-Maximization](https://deweylab.github.io/RSEM/)

   RSEM can be used to quantify transcripts/genes from alignment files produced by STAR or other aligners.

### Installation:
    wget https://github.com/deweylab/RSEM/archive/v1.3.0.tar.gz
    tar -xzf v1.3.0.tar.gz    
    cd RSEM-1.3.0/
    make
    export PATH=$PATH:~/RSEM-1.3.0


# Pseudoalignment/Lightweight alignment Tools

There's an [interesting history to these tools](https://liorpachter.wordpress.com/2015/05/10/near-optimal-rna-seq-quantification-with-kallisto/), but the short of it is that by eschewing approximate alignment of full reads for exact alignment of constituent k-mers, they make surprisingly-small compromises in accuracy for blindingly fast increases in speed.

Importantly, these are not true 'alignment' tools (because they don't identify/report genomic coordinates), but rather highly-efficient transcript quantification tools.

 ## Kallisto
[No overly-elaborate anagram](https://pachterlab.github.io/kallisto/about)

 ### Installation:
    wget https://github.com/pachterlab/kallisto/releases/download/v0.43.1/kallisto_linux-v0.43.1.tar.gz
    tar xvzf kallisto_linux-v0.43.1.tar.gz
 
 ## Salmon
[For this one either](https://combine-lab.github.io/salmon/)
 ### Installation:
    wget https://github.com/COMBINE-lab/salmon/releases/download/v0.8.2/Salmon-0.8.2_linux_x86_64.tar.gz
    tar xvzf Salmon-0.8.2_linux_x86_64.tar.gz
