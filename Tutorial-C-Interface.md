#C Interface

The C interface can be used to interact with the LibNet library through a terminal on either Linux or Mac OSX operating systems. 

##Installation

In order to run the c interface you will first need to run the following commands:

    make (from the project's root directory)  
    cd bin  
    ./generateHash  <filepath to your pathway file>  
    cd ../net  
    make  

Once the LibNet shared library has been created (net/lib/libnet.so on linux or net/lib/libnet.dynlib on OSX) the c interface should be made. 

    cd c_interace (from the project's root directory
    make

