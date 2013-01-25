Interaction with the OpenAPI typically occurs for the following scenario's. 

### Getting a task
Use case: a user has queried the OpenML Website for tasks, and now wants the workbench to load a specific task.

![task.search](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/api.tasks.search.png)

A task_id is sent to the [openml.tasks.search](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_tasks_search) service, which will return a task file, or an error if the task is unknown.

##### Task.XML 
A task defines exactly what input data is given to, and what output data is expected from the implementation. See the [[XML/Schemas/task.xsd]].
