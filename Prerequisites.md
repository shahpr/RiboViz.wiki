##Input files
Merge all fastq files from an experiment into a single fastq file `data.fq`

    cat file1.fq >> data.fq
    cat file2.fq >> data.fq
    .
    .
    .

##Download coding and rRNA sequences
Download _S. cerevisiae_ rRNA sequences from [here](google.com).

Download _S. cerevisiae_ coding sequences from [here](google.com).

##Generate [Bowtie]() indices
[Bowtie]() indices will be used for mapping raw sequencing reads to either ribosomal RNA or ORFs in yeast.

    bowtie-build rRNA.fa rRNA_bowtie
    bowtie-build Scer.fa Scer_bowtie