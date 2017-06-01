The use of RNA-seq alignment tools (even pseudoalignment) requires an index generated from the organism's genome.

Fasta files for this can be obtained from either NCBI or Ensembl.  It is important to get fasta files for the autosomal chromosomes, sex chromosomes, and mitochondrial genome.  After they are downloaded, they need to be gunzipped and combined into a single file.

## Ensembl Release 88 (GRCh38):

    cd ~
    mkdir genome
    chdir genome

    wget ftp://ftp.ensembl.org/pub/release-88/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{1..22}.fa.gz
    wget ftp://ftp.ensembl.org/pub/release-88/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{MT,X,Y}.fa.gz
    gunzip -c Homo_sapiens.GRCh38.dna.chromosome.* > GRCh38_r88.all.fa

A GTF file can be used to provide annotation for the index (or later conversion of transcripts to genes).  Note that you not only need the GTF file associated with the version of your genome fasta files, but that also uses the same chromosome notation (e.g. "Chr:1" or "1").  

## Gencode Release 26 Annotation (For Ensembl Release 88):
    
    cd ~
    mkdir gtf
    chdir gtf

    wget ftp://ftp.ensembl.org/pub/release-88/gtf/homo_sapiens/Homo_sapiens.GRCh38.88.gtf.gz
    gunzip Homo_sapiens.GRCh38.88.gtf.gz