#Large Benchmark Dataset

##Description

This dataset has been provided by [bnlearn repository](http://www.bnlearn.com/bnrepository/) (an R package for Bayesian network learning and inference). This dataset is used for benchmarking the LibNet tool and to show the speed at which the tool can perform learning and inference on a typical large dataset. 

###files

Large benchmark dataset can be found in the folder /test/large-network/

####Pairwise interaction File 

The pairwise interaction file, munin4_pariwise.txt, should first be used to generate the hash for the LibNet tool. Once the hash has been generated the LibNet shared object should be generated (cd net; make clean; make; cd ..). At his point the pairwise interaction file can be use to create a logical factorgraph using either the R or C interface.

####Observed Data Files
| Name                | Percent of Nodes Observed|
|---------------------------|--------------|
| visibleSet_0.5.txt | 50% | 
| visibleSet_0.7.txt | 70% |
| visibleSet_0.9.txt | 90% | 

####Generating Learnt Factorgraph file - Learning (estimated parameters)

In order to generate a learnt factorgraph you will need to use the logical factorgraph, that you created from the pairwise interaction file, in combination with one of the three observed data files. 

####Generating Posterior probabilities - Inference

When generating the posterior probabilities you can either use a logical or learnt factorgraph in combination with one of the three observation files. 