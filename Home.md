Welcome to the tama wiki!

This page serves as an introduction to the TAMA package. 

**Installation**

To use the tools in this repository you should create a git clone on your system. To do this, go to the folder where you would like the git clone to be placed and enter this in the command line:

git clone https://github.com/GenomeRIK/tama

Make sure to supply the full path to the scripts when running or add the path to your bash profile. 

You will need: 
1. Python 2
2. Biopython module

See here for links to manuals for specific tools:

[Tama Collapse](https://github.com/GenomeRIK/tama/wiki/Tama-Collapse)

[Tama Merge](https://github.com/GenomeRIK/tama/wiki/Tama-Merge)

**Introduction**

TAMA is a bioinformatics package intended to be used for constructing transcriptome/genome annotations. TAMA is ideal for working with Iso-Seq (long read RNA sequencing) data. However, due to its modular nature, it can be used for other data types as well. 

The core philosophy behind TAMA is to provide a modular set of tools with full algorithm transparency. This is intended to make the package extremely flexible with respect to analysis goals and to give users more control over how the data is processed. 

![](https://user-images.githubusercontent.com/29868736/56591091-09065380-65e0-11e9-8b98-d09da95d7377.png)

**Iso-Seq Processing**

Processing Iso-Seq data is comprised of three main goals: 

1. Error correction
2. Mapping
3. Removing redundancy

These goals are achieved through the various steps of Iso-Seq processing:

1. Primary error correction, aka Circular Consensus Sequence (CCS) calling
2. Classify
3. Iterative Clustering for Error correction (ICE)
4. GMAP
5. Collapse
6. Merge

You can see a visual representation of the pipeline below: 

![Iso-Seq Pipeline](https://github.com/GenomeRIK/tama/blob/master/images/Pipeline2.png)

Steps 1-3 must be performed using the Official Iso-Seq software:
[Iso-Seq Tofu](https://github.com/PacificBiosciences/cDNA_primer)

Step 4 is a mapper that is included in the official Iso-Seq package but can be installed separately directly from the developer. 

Step 5 and 6 is where TAMA jumps in.




**Detailed explanations of Iso-Seq pipeline:**

**1. Primary error correction, aka Circular Consensus Sequence (CCS) calling**

This is the very first step in processing raw Iso-Seq data. Currently, there are no alternative software for performing this step. You must use the official Iso-Seq software. In this step, a "multiple" sequence alignment is performed on each read so that the subreads can be used to do error correction. The resulting file is in fasta format and contains the error corrected single read termed Read of Insert (ROI). 
More information can be found here: 
[Iso-Seq Primary Error Correction](https://github.com/PacificBiosciences/cDNA_primer/wiki/Understanding-PacBio-transcriptome-data)

**2. Classify**

This step uses the fasta file from the first step to do several things: remove adapters, remove poly-A tails, and remove artificial concatemers. The end result is a fasta file with the transcript sequence represented from 5' to 3' with no adapters or poly-A tails. It is important to note that this step requires the adapter sequences used during library preparation. In the SMRT Portal (GUI version) software you currently cannot choose the adapter sequences and the official adapater sequences are used by default. However, in the command line version (Tofu), you can supply your own fasta file with adapter sequences. Thus if you used different adapter sequences (i.e. 5' cap selection kits), you will need to run the command line version. 
More information can be found here:
[Iso-Seq Classify](https://github.com/PacificBiosciences/cDNA_primer/wiki/RS_IsoSeq-%28v2.3%29-Tutorial-%231.-Getting-full-length-reads) 

**3. Iterative Clustering for Error correction (ICE)**

This step takes the output from step 2 and clusters the transcript sequences by similarity. It then makes a multiple alignment of each cluster and performs error correction using this alignment. This step is optional and if you are interested in allele specific expression/transcript phasing, you should not run this step as it can removed allele specific sequence variation.
More information can be found here:
 [Iso-Seq ICE](https://github.com/PacificBiosciences/cDNA_primer/wiki/RS_IsoSeq-%28v2.3%29-Tutorial-%232.-Isoform-level-clustering-%28ICE-and-Quiver%29)

**4. GMAP**

This step can take inputs from either the Classify step or the ICE step. GMAP just maps the transcript sequences onto a genome assembly. You can also use any other mapper/aligner that can deal with long read splice aware mapping. 

**5. TAMA Collapse**

This step takes a bam/sam file from the transcript mapping and collapses redundant transcripts based on genomic location. The official Iso-Seq pipeline contains a script for this which can be found here:
[Iso-Seq Collapse](https://github.com/PacificBiosciences/cDNA_primer/wiki/tofu-Tutorial-(optional).-Removing-redundant-transcripts)

However, it is important to note that under its current implementation, it cannot handle Iso-Seq data from 5' cap selected libraries. 

TAMA Collapse performs this step. It can handle all Iso-Seq libraries and gives the user much more control over how the collapsing is done. 
TAMA Collapse also provides the following information:
1. Source information for each predicted feature
2. Variation calling
3. Genomic poly-A detection
4. Strand ambiguity

You can find out more about using TAMA Collapse here:
[TAMA Collapse](https://github.com/GenomeRIK/tama/wiki/Tama-Collapse)

**6. TAMA Merge**

Merging is the process of combining multiple transcriptomes. For instance, if you have Iso-Seq data for different tissue types you might want to process them separately and then combine them at the end to use as a transcriptome for downastream analysis. However, the act of merging transcriptomes is non-trivial with respect to choosing what criteria to use to merge transcript models. You probably would also like to keep a record of which models from your merged transcriptome came from which source. TAMA Merge was developed to deal with this. 

You can find more information here:
[TAMA Merge](https://github.com/GenomeRIK/tama/wiki/Tama-Merge) 
