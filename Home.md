## Introduction
Orca is a scalable and distributed commandline tool to do performance testing written in Java. Currently it only supports REST Api's performance testing. It provides interactive shell where user can submit a performance job for rest apis. For high load generation requirement, Users can create a cluster of nodes and submit job to cluster. For Dynamic request body and Url generation Orca has inbuilt features, Users have to provide only a template file and supporting data file.

## Installation
There are two options to use orca:

### Use binary  
    
    To install download the latest version of Orca from release section. Uncompress it. After expanding the
    compressed file you will find a orca.sh file in orca folder. Orca runs in three different modes

* **standalone**  

    To start orca in stanalone you don't need any further action, just run the command:

    sh orca.sh -mo standalone

    Once you run it you should see a console with "Orca>>". Your orca has started.

* **master**  
  
    To start orca in master mode you need to first open application.conf file. Once you open it you need to 
    change the ip from 127.0.0.1 to your machine IP(accessible over network). Then run the following command:
    
    sh orca.sh -mo master -ho [your_machine_ip] //YES you have to provide it here also and it should match
                                                  application.conf value.

    Once you run it you should see a console with "Orca>>". Your orca has started.

* **slave**  

    If you are running slave on same machine as master you need to open application.conf and change the
    default port from 2552 to some other port. Next open orca.sh and change JMX port from 9090 to some
    other port. Then run the following command:
    
    sh orca.sh -mo slave 

    Once you run it you should see a console with "Orca>>". Your orca has started.

### Build from source
* Clone the repo.
* Install Java 8+, maven 3+
* run mvn clean package (it will build your jar and the compressed files. You can use any of it.)

## Operation Modes and commands supported
*  **Standalone :**  

   Standalone mode is the simplest mode in which you can run Orca. You can start orca using following command
   in standalone.
   `./orca.sh -mo standalone`  
   Once you are on Orca console you can type  
   `--help | -h to see what all commands are supported.`

   Commands:
     * --start | -s  
       Using this command you can submit a performance job. Below are the options that are supported by this
       command:

       * --url | -U               Url to make http requests eg: http://localhost:8080/index.html.  
       * --durationMode | -DM     You can run a job either for a given number of iterations or for number of
                                seconds, for repeat mode set false value, for duration mode set true.  
       * --repeats | -R           Number of hits you want to make during performance test.  
       * --concurrency | -C       Number of parallel connections  
       * --method | -M            Http method possible values are GET, POST, PUT, DELETE, HEAD, OPTIONS  
       * --header | -H            Http header to send, you can have multiple headers eg -H 'Content-
                                Type:application/json'  
       * --data | -D              Static request data to send.  
       * --template | -TF         Mustache template file path, which serves as data template to create dynamic
                                request data.  
       * --dataFile | -DF         Json datafile which has data to fill the data template and generate final
                                request data.  
       * --cookie | -CO           Http cookie to send eg: -CO '{"name": "test-cookie", "value": "test-value",
                                "domain": "orca.com", "path": "/"}'  
     * --stop | -st  
       Using this command you can stop the current running performance job.  

     * --pause | -p  
       Using this command you can pause current running performance job.  

     * --resume | -re  
       Using this command you can resume currently paused performance job.  

     * --exit | -e  
     	Using this command you can exit the orca console.  

*  **Cluster Mode:**  
   Orca can run in cluster mode. In cluster mode one of the node is master and all other nodes connect to 
   master as slaves. Performance jobs are submitted to master, master sends job to all the slaves and all the
   nodes then run the job. When nodes are done generating load, they send all the metrics to master and then
   master generates a combined report. So to run orca in cluster node first start master on one node using
   following command (You might have to change config, please refer installation section before running 
   following command):  

   `./orca.sh -mo master -ho [machine ip] ` 

   After starting master, start the slaves using following commands:  

   `./orca.sh -mo slave. `  

   Once both are started you can type  
   ` --help | -h on orca console to see supported commands. `  

   **Master Commands:**
     * --start | -s 
       Using this command you can submit a performance job. Below are the options that are supported by this command:

       * --url | -U               Url to make http requests eg: http://localhost:8080/index.html.  
       * --durationMode | -DM     You can run a job either for a given number of iterations or for number of
                                seconds, for repeat mode set false value, for duration mode set true.  
       * --repeats | -R           Number of hits you want to make during performance test.  
       * --concurrency | -C       Number of parallel connections  
       * --method | -M            Http method possible values are GET, POST, PUT, DELETE, HEAD, OPTIONS  
       * --header | -H            Http header to send, you can have multiple headers eg -H 'Content-
                                Type:application/json'  
       * --data | -D              Static request data to send.  
       * --template | -TF         Mustache template file path, which serves as data template to create dynamic
                                request data.  
       * --dataFile | -DF         Json datafile which has data to fill the data template and generate final
                                request data.  
       * --cookie | -CO           Http cookie to send eg: -CO '{"name": "test-cookie", "value": "test-value",
                                "domain": "orca.com", "path": "/"}'  
     * --stop | -st  
       Using this command you can stop the current running performance job.

     * --pause | -p   
       Using this command you can pause current running performance job.  

     * --resume | -re  
       Using this command you can resume currently paused performance job.  

     * --exit | -e   
     	Using this command you can exit the orca console.  

     * --clusterDetails| -cd  
        Using this command, you can see the cluster details like number of nodes in cluster, is cluster busy or
        free etc.  

    **Slave Commands:**
     * --connect | -cn  
       Using this command you can connect to master node. Below are the options required for this command:  

       --masterHost | -MH       Master host to connect to.  
       --masterPort | -MP       Master port to connect to.  

     * --disconnect | -dcn  
       Using this command you can disconnect the node from the master/cluster.  

     * --exit | -e  
       Using this command you can exit the orca console.  

## Dynamic Data:  

Orca has inbuilt support to generate dynamic request data. It uses mustache template to do it. for eg:  

`{ {{#user}}"name":"{{firstName}} {{lastName}}"{{/user}},"accessToken": "{{accessToken}}" }`  

As you can see there are different mustache variables in above template like: {{firstName}}, {{lastName}}, {{accessToken}}. In order to fill these variables we need data which comes from data file. Intention is to support reading data from different sources like file, streams, databases etc. Currently it only supports Json File which has following structure:

```json
{
	"bodyParams": {
	  "user" : {
	     "type": "USE_MULTIPLE",
	     "values": [{
	       "firstName": "Shwet",
	       "lastName": "Shashank"
	     },
	     {
	       "firstName": "Shwet1",
	       "lastName": "Shashank1"
	     },
	     {
	       "firstName": "Shwet2",
	       "lastName": "Shashank2"
	     }]
	  }
	},
	"urlParams": {
	  "userId": {
	    "type": "USE_ONCE",
	    "values": [1,2,3,4,5,6,7,8,9,10,11]
	  }
	},
	"generators": {
	  "userId": {
	    "type": "NUMERIC",
	    "properties": {
	      "limit": "100",
	      "offset": "10"
	    }
	  },
	  "accessToken": {
	    "type": "ALPHA_NUMERIC",
	    "properties": {
	    	"length": "10"
	    }
	  }
	}
}
```

As you can see there are three different sections in the Json bodyParams, urlParams and generators. First we will talk about bodyParams and urlParams. As names suggest bodyParams are used to fill variable of request bodies, while urlParams are used to fill variable in url. For eg if you define your request body through following mustache template:

`{ {{#user}}"name":"{{firstName}} {{lastName}}"{{/user}} }`

At runtime orca will fill the value with one of the values of **user** variable. Similarly if you have a url like `http://localhost/user/{{userId}}` orca will fill it with one of the values of **userId** defined in urlParams. If you look at the variables defined in bodyParams and urlParams they have a type associated with them currently supported types are:  

USE_MULTIPLE: It means variable value can be used any number of time while filling the template.  
USE_ONCE: It means one value of variable can be used at max once while filling the template.  

**Generators**: Other than bodyParams and urlParams, orca supports random generators who generate data at runtime and can be used to fill templates. In your template you need to use @@[variable_name]@@ to use a generator. For eg you can have url http://localhost/user/@@useId@@ Orca at runtime will use userId generator to generate a value and fill urlTemplate at runtime. Types of generators supported.  

      * ALPHA_NUMERIC : This generator generates alpha numeric strings based on the properties. Following
                      properties are supported currently:  

                      length: length of string  
                      characters: A string whose characters will be used to generate final string.  


      * NUMERIC: This generator generates a number between an offset and limit.  

                      offset: Numbers will be generated bigger than offset.  
                      limit: Number will be generated lesser than limit.  

      * String: This generator generates Strings. It supports two properties:  

                      length: length of string  
                      characters: A string whose characters will be used to generate final string.  
