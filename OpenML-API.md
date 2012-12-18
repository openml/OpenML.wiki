## Services (work in progress)
Full documentation on: http://expdb.cs.kuleuven.be/expdb/apidocs.php

### getTaskById(taskID) -- (in progres, by Jan)
Url: http://expdb.cs.kuleuven.be/expdb/api/?f=getTaskById&id=<taskID>
Params: taskID (GET)
Client wants to retrieve the task belonging to a certain ID. Server returns an XML file with the complete task, or in case of failure a two line string, containing error code 0 on the first line and the error message on the second line. 

### getDatasetdescriptionById(datasetDescriptionId)
Url: http://expdb.cs.kuleuven.be/expdb/api/?f=getDatasetdescriptionById&id=<datasetDescriptionId>
Params: datasetDescriptionId (GET)
Client wants to retrieve the dataset belonging to this ID. Server returns an XML file with the complete data set description, or in case of failure a two line string, containing error code 0 on the first line and the error message on the second line. 

### registerWorkflow(workflowImplementation, workflowDescription) -- (to do)
Client wants to register a new workflow and uploads its description. This can be a .zip file and an associated textual description. Server does basic checks and returns a workflow ID. Possibly, the workflow is already registered, in that case simply the ID is returned.

### submitRun(Predictions,RunDescription) -- (to do)
Client uploads the predictions obtained for a given task, together with the workflowID and optionally additional workflow settings (e.g. parameter settings). Server computes evaluation measures stated in the task file and returns the computed scores. If no scores are requested, simply acknowledge receipt.