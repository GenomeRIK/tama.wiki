This set of tools in TAMA-GO is used to split files for parallel processing. 


'''tama_mapped_sam_splitter.py'''

To split mapped and sorted SAM/BAM files for input into TAMA Collapse use tama_mapped_sam_splitter.py.

USAGE: 

python tama_mapped_sam_splitter.py sam_file num_output output_prefix

''sam_file '' - This is the mapped and sorted SAM or BAM file.

''num_output '' - This is the number of splits you want to make. However, the true output may differ from this if there are large chromosomes which interfere with even splitting. For example, if you put 10 here then you will get at least 10 split files but possibly more depending on chromosome sizes. 

''output_prefix'' - Theis prefix will be used for the output files along with the number of the split file.

