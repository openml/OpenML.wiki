All members of the OpenML development team have access to two repositories, i.e., website and OpenML (name will change). The website repository contains everyting related to the website, e.g., frontend, API, etc. All is written in PHP. The OpenML repository contains various extensions to OpenML, such as the Weka package, the MOA build, and the ``Webapplication''. The webapplication is a key component to the website, enabling evaluation of runs, generation of splits and other operations that rely on the Weka API.

# OpenML repository
The OpenML repository contains various extensions to OpenML. 

## Webapplication
The webapplication is written in Java, and heavily relies on various parts of the Weka API, such as the ARFF parser and Evaluation engine. It is invoked from the PHP code by means of a CLI interface. Typically, a call looks like this:

`java -jar webapplication.jar -f evaluate_run -r 500`

Which in this case executes the webapplication jar, invokes the function "evaluate run" and gives it parameter run id 500. In this case, the response is a call to the OpenML API uploading evaluation results to the OpenML database. Note that in this case the PHP website invokes the Java webapplication, which makes a call to the PHP website again, albeit another endpoint. 

The webapplication does not have direct writing rights into the database. All communication to the database goes by means of the [OpenML Connector](http://search.maven.org/#search|ga|1|g%3A%22org.openml%22), which communicates with the OpenML API. As a consequence, the webapplication could run on any system, i.e., there is no formal need for the webapplication to be on the same server as the website code. This is important, since this created modularity, and not all servers provide a command line interface to PHP scripts.

Another example is the following:

`java -jar webapplication -f all_wrong -r 81,161 -t 59`

Which takes a comma separated list of run ids (no spaces) and a task id as input and outputs the test examples on the dataset on which all algorithms used in the runs produced wrong examples (in this case, weka.BayesNet_K2 and weka.SMO, respectively). An error will be displayed if there are runs not consistent with the task id in there. 

### Extending the Webapplication

The bootstrap class of the webapplication is

`org.openml.webapplication.Main`

It uses a switch-like if - else contruction to facilitate the functionalities of the various functions. Additional functions can be added to this freely. From there on, it is easy to add functionality to the webapplication. 

Parameters are handled using the Apache Commons CommandLineParser class, which makes sure that the passed parameters are available to the program. 