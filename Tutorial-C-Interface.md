#C Interface

The C interface can be used to interact with the LibNet library through a terminal on either Linux or Mac OSX operating systems. 

##Two ways to use the command line interface:
1. The first way is to put the paths to both the input and output files into a configuration file, in the same format as the config/example.ini file, and then use flags to configure and to run the program. In order to learn more about the flags go to the bin folder and type ./libnet --help.  
2. The second way is to use the interactive interface by typing the command ./libnet --interactive from the bin folder. This will guide you through the analysis by prompting you for the relevant information. In interactive mode all information is entered in by the user and no information is taken from configuration files. 

##Installation

In order to run the c interface you will first need to run the following commands:

    make (from the project's root directory)  
    cd bin  
    ./generateHash  <filepath to your pairwise interaction file> (for this example you can choose ../test/data1/munin4_pairwise.txt)  
    cd ../net  
    make
    cd ..  

Once the LibNet shared library has been created (net/lib/libnet.so on linux or net/lib/libnet.dynlib on OSX) the c interface should be made. 

    cd c_interace (from the project's root directory)
    make
    cd ..

##Generating hash for new pathway

In order to use a new pathway for the generateHash command:

    cd bin (from the project's root directory)
    ./generateHash <filepath to new pairwise iteration file>
    cd ../net
    make clean; make
    cd ../c_interface
    make clean; make
    cd ..

##C interface

###Flag based interace

    ./libnetc --help  (to get a list of all the parameters you can set)

The main flags to set are "inifile", "generate-pathway", "inference" and "learning". The inifile flag specifies the file paths to both the input and output files. See the config/example.ini file to see a config file that has already been generated. 

##Usage

libnetc [-gil] [--interactive] [--inifile=inifile] [--inference_use_logical_factorgraph] [--number-of-states=<int>] [--em-max-iterations=<int>] [--training-samples=<int>] [--log-likelihood-change-limit=<double>] [--parameters-change-limit=<double>] [--logging-on] [--help] [--version]  

###Flag descriptions  
 -g, --generate-pathway    Generate factorgraph from reaction logic  
 -i, --inference           Run inference on dataset  
 -l, --learning            Run learning on dataset  
 --interactive             Interactive mode  
 --inifile=inifile         File to be use to describe configuration of analysis  
 --inference_use_logical_factorgraph Set this flag if for inference you would like to use the logic factorgraph file (created from pairwise interaction file) instead of the learnt factorgraph file for inference  
 --number-of-states=<int>  Number of states for pathway (default is 3)  
 --em-max-iterations=<int> Maximum number of iterations for expectation maximization - used in learning step (default is 4000)  
 --training-samples=<int>  Number of training samples used in expectation mimization - used in learning step(default 400)  
 --log-likelihood-change-limit=<double> Stop criteria threshold for expectation maximization - used in learning step (default 1e-5)  
 --parameters-change-limit=<double> Stop criteria threshold for expectation maximization parameters -used in learning step (default 1e-3)  
 --logging-on              Set this flag if you would like the learning step to produce status output into a log file (this file will have the same name as the estimate parameters file with .log appended to the end)  
 --help                    Display help and exit  
 --version                 Display version information and exit  

####Example Command

    ./libnetc --inifile=../config/test-data1_0.9_0.9.ini --generate-pathway --learning --inference --number-of-states=2 --inference_use_logical_factorgraph

#####Output

Generating factorgraph with number of states: 2
	Logic factorgragh has been output into the following pathway file: ../test/data1/logical_factorgraph.txt
	Factorgraph generation completed

Running Learning with Max iterations: 4000, number of states: 2, log likelilhood change limit: 1.000000e-05, parameters change limit: 1.000000e-03, logging: 0 
	Estimated Parameters (learnt factorgraph) have been written to: ../test/data1/estimated_parameters_0.9.txt
	Learning completed

Running Inference with number of states: 2
	Posterior probabilities have been written to the following file: ../test/data1/posterior_probabilities_0.9_0.9.txt
	Inference completed



To use the interactive interface use the following command

    ./libnetc --interactive

This command will perform all three major steps of the analysis with the files specified in the example.ini file.

###Interactive

Interactive mode will guide you through the analysis. You will be prompted to input the paths to both input and output files. 

####Example Session
<pre>
Starting Interactive Mode
>>
Would you like to generate a logical factorgraph file from pairwise interactions [Y/n] y

Gathering information required to generated the factorgraph file from pairwise interactions
	Enter pairwise interaction filepath (input):  ../test/data1/munin4_pairwise.txt
	Enter logical factorgraph filepath (output):   ../test/data1/logical_factorgraph.txt
	Enter number of states[default 3]: 2

Generating Factorgraph file from pairwise interactions:	../test/data1/logical_factorgraph.txt
	Factorgragh has been output into the following factorgraph file: ../test/data1/logical_factorgraph.txt
	Factorgraph generation completed

Would you like to perform learning [Y/n] y

Gathering information required to perform learning
	Enter observed data filepath (input):  ../test/data1/visibleSet_0.9.txt
	Enter estimated parameters (output) filepath:  ../test/data1/estimated_parameters_0.9.txt
	Would you like to have a log be generated for monitoring progress. If yes the status will be outputted to screen as well. [Y/n]  y
	Enter max number of iterations for expectation maximization [default 400]: 
	Enter the stop criteriion log likelihood change limit [default 1e-5]: 
	Enter the stop criteriion parameters change limit [default 1e-3]: 
	Enter map flag (1 or 0) [default 1]: 
Running Learning
	Estimated Parameters have been written to the following file: ../test/data1/estimated_parameters_0.9.txt
	Learning completed

Would you like to perform inference [Y/n] y

Select yes if you would like to use a learnt factorgraph (estimated parameters from learning) file vs a logical factorgraph file [Y/n] n

Gathering information required to perform inference
	Enter observed data filepath (input):  ../test/data1/visibleSet_0.9.txt          
	Enter posterior probabilities filepath (output):  ../test/data1/posterior_probabilities_0.9_0.9.txt
Running Inference
	Posterior probabilities have been written to the following file: ../test/data1/posterior_probabilities_0.9_0.9.txt
	Inference completed

Analysis Complete
</pre>