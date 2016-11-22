Merge all fastq files from an experiment into a single fastq file ```data.fq```

Trim adapters from reads

`cutadapt --trim-n -O 1 -m 5 -a <3' adapter> -o data.trim.fq data.fq`

Remove reads that map to ribosomal RNAs (rRNAs)

