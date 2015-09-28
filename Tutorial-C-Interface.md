#C Interface

The C interface can be used to interact with the LibNet library through a terminal on either Linux or Mac OSX operating systems. 

##Two ways to use the command line interface:
1. The first way is to put the paths to both the input and output files into a configuration file, in the same format as the config/example.ini file, and then use flags to configure and to run the program. In order to learn more about the flags go to the bin folder and type ./libnet --help.  
2. The second way is to use the interactive interface by typing the command ./libnet --interactive from the bin folder. This will guide you through the analysis by prompting you for the relevant information. In interactive mode all information is entered in by the user and no information is taken from configuration files. 

##Installation

In order to run the c interface you will first need to run the following commands:

    make (from the project's root directory)  
    cd bin  
    ./generateHash  <filepath to your pairwise interaction file>  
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

####Example Command

    ./libnetc --inifile=../config/example.ini 



To use the interactive interface use the following command

    ./libnetc --interactive

This command will perform all three major steps of the analysis with the files specified in the example.ini file.

###Interactive

Interactive mode will guide you through the analysis. You will be prompted to input the paths to both input and output files. 

####Example Session
<pre>
Starting Interactive Mode
>>
Would you like to generate a logical factorgraph file from pairwise interactions [Y/n] 

Gathering information required to generated the factorgraph file from pairwise interactions
	Enter pairwise interaction filepath (input):  ../test/data1/JE_Network.txt 
	Enter logical factorgraph filepath (output):  ../test/data1/JE_Network_FG.txt 
	Enter number of states[default 3]: 

Generating Factorgraph file from pairwise interactions:	../test/data1/JE_Network_FG.txt
	Factorgragh has been output into the following factorgraph file: ../test/data1/JE_Network_FG.txt
	Factorgraph generation completed

Would you like to perform learning [Y/n] 

Gathering information required to perform learning
	Enter observed data filepath (input):  ../test/data1/JE_network_dd.txt 
	Enter estimated parameters (output) filepath:  ../test/data1/estimated_parameters.txt
	Would you like to have a log be generated for monitoring progress. If yes the status will be outputted to screen as well. [Y/n]  y
	Enter max number of iterations for expectation maximization [default 400]: 
	Enter the stop criteria threshold [default 1e-3]: 
	Enter map flag (1 or 0) [default 1]: 
Running Learning
	Estimated Parameters have been written to the following file: ../test/data1/estimated_parameters.txt
	Learning completed

Would you like to perform inference [Y/n] 

Select yes if you would like to use a learnt factorgraph (estimated parameters from learning) file vs a logical factorgraph file [Y/n] 

Gathering information required to perform inference
	Enter observed data filepath (input):  ../test/data1/JE_network_dd.txt       
	Enter posterior probabilities filepath (output):  ../test/data1/posterior_probabilities.txt 
Running Inference
	Posterior probabilities have been written to the following file: ../test/data1/posterior_probabilities.txt
	Inference completed

Analysis Complete
</pre>