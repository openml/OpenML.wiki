OpenML extension for RapidMiner introduces new operators in RapidMiner which enable the users to fetch, execute OpenML Tasks.

* How to handle OpenML API login?

* What operators to implement?
  * Fetch openml task
  * Fetch openml/rapidminer flow
  * Submit flow
  * Submit run
  

## Read OpenML Task
 This operator takes taskId as a parameter and fetches the data for a OpenML task locally. This operator can be used as a building block for any OpenML task/

## X-Config-prediction
  This operator takes the data fetched the "Read OpenML Task" Operator and executes a OpenML Prediction task on the data and produces the results that could be uploaded to the OpenML Server.

## TO BE DONE
### OpenML Results Uploader
### OpenML Clustering task executor


## ScreenShots

### Process Setup

![OpenMLClassficationTaskInRapidMiner](https://raw.github.com/joaquinvanschoren/OpenML/master/RapidMiner/ClassficiationTask.png)

![Process]
(https://raw.github.com/joaquinvanschoren/OpenML/master/RapidMiner/Process.png)

### Parameter view

![Read OpenML Task parameter view]
(https://raw.github.com/joaquinvanschoren/OpenML/master/RapidMiner/ReadOpenMLTaskParameter.png)

### Results
![Results for OpenML Classification Task]
(https://raw.github.com/joaquinvanschoren/OpenML/master/RapidMiner/Results.png)

### Preference

![Preference](https://raw.github.com/joaquinvanschoren/OpenML/master/RapidMiner/preference.png)