
This is the manual for running the ORF and NMD prediction pipelines. 

This manual assumes that you have run TAMA Collapse or TAMA Merge and now have a bed file in their respective formats.

Other software and data required for this pipeline:
1. Bedtools
2. Blastp
3. Uniref database files


Pipeline:
1. Converting the bed files into fasta files

Use Bedtools to convert your bed file into a fasta file.

Example command:
bedtools getfasta -name -split -s -fi ${fasta} -bed ${bed} -fo ${outfile} 

fasta - this is the fasta file for the genome assembly
bed - this is the bed12 file for the annotation
outfile - this is the name of the output fasta file




