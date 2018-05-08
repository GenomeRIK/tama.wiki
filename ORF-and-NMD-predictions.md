
This is the manual for running the ORF and NMD prediction pipelines. 

This manual assumes that you have run TAMA Collapse or TAMA Merge and now have a bed file in their respective formats.

**Other software and data required for this pipeline:**
1. Bedtools
2. Blastp
3. Uniref database files


## **Pipeline:**

### **1. Converting the bed files into fasta files**

Use Bedtools to convert your bed file into a fasta file.

Example command:

**_bedtools getfasta -name -split -s -fi ${fasta} -bed ${bed} -fo ${outfile}_**

fasta - this is the fasta file for the genome assembly

bed - this is the bed12 file for the annotation

outfile - this is the name of the output fasta file


### **2. Getting open read frames (ORF) from the transcript sequences**

Use tama_orf_seeker.py to get ORF amino acid sequences.

Example command:

**_python tama_orf_seeker.py  -f ${fasta} -o ${outfile}_**

fasta - this is the fasta file for your transcript sequences that you produced in the previous step

outfile - the name of the output fasta file which contains the ORF amino acid sequences


### **3. Blasting the amino acid sequences against the Uniprot/Uniref protein database**

Use blastp and a local Uniref database to find protein hits.

Example command:

**_blastp -evalue 1e-10 -num_threads 16 -db ${uniref} -query ${orf}_**

uniref - Uniref/Uniprot fasta file

orf - ORF fasta file from previous step

Note: This paramter "-num_threads 16" specifices using 16 threads. Please adjust for your system. 


### **4. Parsing the Blastp output file for top hits**

Use tama_orf_blastp_parser.py to parse the results from Blastp.

Example command:

**_python tama_orf_blastp_parser.py -b ${blastp} -o ${outfile}_**

blastp - output from Blastp in previous step

outfile - name of output file from parsing


### **5. Create new bed file with CDS regions**

Use tama_cds_regions_bed_add.py to create the annotation bed file with CDS regions added.

Example command:

**_python tama_cds_regions_bed_add.py -p ${orf} -a ${bed} -f ${fasta} -o ${outfile}_**

orf - The output file from the previous step

bed - The bed annotation file that you started with in this pipeline

fasta - The transcript fasta file from the first step

outfile - The output bed file with CDS regions


### **Explanation of Output:**





