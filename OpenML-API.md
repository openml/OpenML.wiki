## Services (work in progress)
Full documentation on: http://expdb.cs.kuleuven.be/expdb/apidocs.php

## To get started:
### openml.task.search(task_id)
Url: http://expdb.cs.kuleuven.be/expdb/api/?f=openml.task.search&task_id=<task_id>

Params: task_id (GET), e.g. task_id=1 gives you the test task for Iris

Client wants to retrieve the task belonging to a certain ID. Server returns an XML file with the complete task, or in case of failure a two line string, containing error code 0 on the first line and the error message on the second line. 

### openml.data.description(data_id)
Url: http://expdb.cs.kuleuven.be/expdb/api/?f=openml.data.description&data_id=<data_id>

Params: data_id (GET), retrieve this id from the task file

Client wants to retrieve the dataset belonging to this ID. Server returns an XML file with the complete data set description, or in case of failure a two line string, containing error code 0 on the first line and the error message on the second line. 

### registerWorkflow(workflowImplementation, workflowDescription) -- (to do)
Client wants to register a new workflow and uploads its description. This can be a .zip file and an associated textual description. Server does basic checks and returns a workflow ID. Possibly, the workflow is already registered, in that case simply the ID is returned.

### submitRun(Predictions,RunDescription) -- (to do)
Client uploads the predictions obtained for a given task, together with the workflowID and optionally additional workflow settings (e.g. parameter settings). Server computes evaluation measures stated in the task file and returns the computed scores. If no scores are requested, simply acknowledge receipt.