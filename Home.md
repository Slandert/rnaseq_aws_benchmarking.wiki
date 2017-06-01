## Download Ensembl Release 88:
    wget ftp://ftp.ensembl.org/pub/release-88/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{1..22}.fa.gz
    wget ftp://ftp.ensembl.org/pub/release-88/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{MT,X,Y}.fa.gz
    gunzip -c Homo_sapiens.GRCh38.dna.chromosome.* > GRCh38_r88.all.fa

## Gencode Release 26 Annotation:
    wget ftp://ftp.ensembl.org/pub/release-88/gtf/homo_sapiens/Homo_sapiens.GRCh38.88.gtf.gz

## STAR Installation:
    `sudo apt-get update`
    `sudo apt-get install make`
    `sudo apt-get install zlib1g-dev`

    `sudo apt install gcc`
    `sudo apt install g++`

    `wget https://github.com/alexdobin/STAR/archive/2.5.3a.tar.gz`
    `tar -xzf 2.5.3a.tar.gz`
    `cd STAR-2.5.3a/source`

    `make`
    `export PATH=$PATH:~/STAR-2.5.3a/source`