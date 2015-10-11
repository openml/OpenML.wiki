All members of the OpenML development team have access to two repositories, i.e., website and OpenML (name will change). The website repository contains everyting related to the website, e.g., frontend, API, etc. All is written in PHP. The OpenML repository contains various extensions to OpenML, such as the Weka package, the MOA build, and the ``Webapplication''. The webapplication is a key component to the website, enabling evaluation of runs, generation of splits and other operations that rely on the Weka API.

# OpenML repository
The OpenML repository contains various extensions to OpenML. 

## Webapplication
The webapplication is written in Java, and heavily relies on various parts of the Weka API, such as the ARFF parser and Evaluation engine. 