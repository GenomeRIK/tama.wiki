
This set of tools in TAMA-GO is used to collect all the information regarding supporting reads for each gene/transcript model. 

To find read support for each TAMA Collapse run use tama_read_support_collapse_cluster.py.

USAGE: 

python tama_read_support_collapse_cluster.py trans_cluster.bed cluster_file output_file

trans_cluster.bed - This is the output file from TAMA Collapse.

cluster_file - This is the cluster file form running clustering with the official Iso-Seq pipelines. For Iso-Seq3 the file will look like "prefix.primer_5p--primer_3p.cluster" for Iso-Seq1 the cluster file will look like "cluster_report.csv". Alternatively, if you did not do clustering and mapped the FLNC directly to the genome then you can use the "trans_cluster.bed" file in for the cluster_file input.

output_file - The name that you want the output file to be called. 


OUTPUT:

The format of the output file is as follows:
  gene_id trans_id        gene_num_reads  trans_num_reads cluster_line
  G1      G1.1    5       1       4_c18833:m160316_194043_42149_c100936532550000001823211106101647_s1_p0/27978/2288_50_CCS

cluster_line - This field shows the clusters and reads supporting each transcript model. The field is sub-divided using ";" to delimit between cluster groups, ":" to delimit between cluster name and read name, and "," to delimit between reads names. 




