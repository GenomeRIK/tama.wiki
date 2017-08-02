Welcome to the tama wiki!

This page serves as an introduction to the TAMA package. 

To use the tools in this repository you should create a git clone on your system. To do this, go to the folder where you would like the git clone to be placed and enter this in the command line:

git clone https://github.com/GenomeRIK/tama

Make sure to supply the full path to the scripts when running or add the path to your bash profile. 

See here for links to manuals for specific tools:

[Tama Collapse](https://github.com/GenomeRIK/tama/wiki/Tama-Collapse)

[Tama Merge](https://github.com/GenomeRIK/tama/wiki/Tama-Merge)

**Introduction**

TAMA is a bioinformatics package intended to be used for constructing transcriptome/genome annotations. TAMA is ideal for working with Iso-Seq (long read RNA sequencing) data. However, due to its modular nature, it can be used for other data types as well. 

The core philosophy behind TAMA is to provide a modular set of tools with full algorithm transparency. This is intended to make the package extremely flexible with respect to analysis goals and to give users more control over how the data is processed. 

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

Steps 1-3 must be performed using the Official Iso-Seq software:
[Iso-Seq Tofu](https://github.com/PacificBiosciences/cDNA_primer)

Step 4 is a mapper that is included in the official Iso-Seq package but can be installed separately directly from the developer. 

Step 5 and 6 is where TAMA jumps in. 

![Iso-Seq Pipeline](https://github.com/GenomeRIK/tama/blob/master/images/Pipeline1.png)
   
