## Services (work in progress)
### getTask(taskID)
Client wants to retrieve the task belonging to a certain ID. Server returns an XML file with the complete task.

### registerWorkflow(workflowImplementation, workflowDescription)
Client wants to register a new workflow and uploads its description. This can be a .zip file and an associated textual description. Server does basic checks and returns a workflow ID. Possibly, the workflow is already registered, in that case simply the ID is returned.

### submitRun(Predictions,RunDescription)
Client uploads the predictions obtained for a given task, together with the workflowID and optionally additional workflow settings (e.g. parameter settings). Server computes evaluation measures stated in the task file and returns the computed scores. If no scores are requested, simply acknowledge receipt.