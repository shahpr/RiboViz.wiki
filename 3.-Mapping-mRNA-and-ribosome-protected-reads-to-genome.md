###Trim adapters from reads using [cutadapt]()

    cutadapt --trim-n -O 1 -m 5 -a <3' adapter> -o data.trim.fq data.fq

###Remove reads that map to ribosomal RNAs (rRNAs)
Map reads to rRNA allowing up to 2 mismatches

    bowtie -p <#_of_cores> -v 2 --un data.unmap.trim.fq ./rRNA_bowtie data.trim.fq -S data.rrna_map.sam

###Map non-rRNA reads to yeast genome
We map non-rRNA reads to the yeast genome in two steps. In the first step, we allow two mismatches between the read and the coding sequence. We trim the 5' nucleotide of a read if a mismatch occurs in the first (5' end) base of a read. These mismatches are likely due to the addition of untemplated bases in the 5' ends of reads by reverse transcriptase during cDNA synthesis ([1](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0085270),[2](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4248317/)).

>First map with two allowed mismatches

    bowtie -p <#_of_cores> -v 2 --best ./Scer_bowtie data.unmap.trim.fq -S data.Sc_map1.sam

>Get all uniquely mapped reads

    grep "XA:i" data.Sc_map1.sam > data.Sc_map1_unq.sam

>Trim 5' ends of reads with mismatches

> Second map with a single mismatch

    bowtie -p <#_of_cores> -v 1 -m 1 --best ./Scer_bowtie output.fq -S data.Sc_map2.sam

> Convert output into .BAM files

    cat data.Sc_map2.sam | grep -v XM | samtools view -Sb | samtools sort > output.bam
    samtools index output.bam output.bai