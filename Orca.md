## Introduction
Orca is a scalable and distributed commandline tool to do performance testing written in Java. Currently it only supports REST Api's performance testing. It provides interactive shell where user can submit a performance job for rest apis. For high load generation requirement, Users can create a cluster of nodes and submit job to cluster. For Dynamic request body and Url generation Orca has inbuilt features, Users have to provide only a template file and supporting data file.

## Installation
There are two options to use orca:

  ### Use binary
      To install download the latest version of Orca from release section. Unt it. After expanding the tar you
      can find a orca.sh file. Orca runs in three different modes:

      * **standalone**
        To start orca in stanalone you don't need any further action, just run the command:

        sh orca.sh -mo standalone

        Once you run it you should see a console with "Orca>>". Your orca has started.

      * **master**  

        To start orca in master mode you need to first open application.conf file. Once you open it you need to 
        change the ip from 127.0.0.1 to your machine IP(accessible over network). Then run the following
        command:
    
        sh orca.sh -mo master -ho [your_machine_ip] //YES you have to provide it here also and it should match
                                                      application.conf value.

        Once you run it you should see a console with "Orca>>". Your orca has started.

      * **slave**  

        If you are running slave on same machine as master you need to open application.conf and change the
        default port from 2552 to some other port. Next open orca.sh and change JMX port from 9090 to some
        other port. Then run the following command:
    
        sh orca.sh -mo slave 

        Once you run it you should see a console with "Orca>>". Your orca has started.

  ### Build
      * Clone the repo.
      * Install Java 8+, maven 3+
      * run mvn clean package (it will build your jar and the compressed files. You can use any of it.)

## Operation Modes