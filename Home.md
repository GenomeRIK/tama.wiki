Welcome to the tama wiki!



**Tama Collapse:**


usage: Tama_collapse4.py [-h] [-s S] [-f F] [-p P] [-x X] [-e E] [-c C] [-i I]
                         [-a A] [-m M] [-z Z]

This script collapses mapped transcript models

optional arguments:  
  -h, --help  show this help message and exit  
  -s S        Sorted sam file (required)  
  -f F        Fasta file (required)  
  -p P        Output prefix (required)  
  -x X        Capped flag: capped or no_cap  
  -e E        Collapse exon ends flag: common_ends or longest_ends (default  
              common_ends)
  -c C        Coverage (default 99)  
  -i I        Identity (default 85)  
  -a A        5 prime threshold (default 10)  
  -m M        Exon/Splice junction threshold (default 10)  
  -z Z        3 prime threshold (default 10)  

