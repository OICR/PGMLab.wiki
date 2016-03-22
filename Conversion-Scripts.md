The conversion scripts are located in the bin folder. 


Currently there is only one conversion scrip: gistic-to-obs-file.pl

This scripts takes in copy number data produced by the Gistic tool and creates a observation file with all the nodes that are within a particular database

##Usage

Specify file paths within the script

Run command: perl gistic-to-obs-fuile.pi > <output-path>

##Gistic file

Format:

    Unique.Name  NC_full NC_partial Coding_full Coding_partial CDS_overlaps <sample1 >... <sample n>

The first column (Unique.Name) is expected to the region name contain and the following 4 columns (NC_full NC_partial Coding_full Coding_partial) are expected to have lists of genes that are comma separated and surrounded by quotes. The gene names are expected to be Uniprot (HUGO) Gene names.

##DB ID to name mapping file

Format:

     NodeID  NodeName ReactomeType

This file should be provided by Reactome. We are currently setting up a systematic way to distribute these files. 