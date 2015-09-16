The API will be simplified and modernized.
The old API endpoint will keep running (for now) at: www.openml.org/api/
A new endpoint will be made available at: api.openml.org/v1/xml/

Below is an overview of how functions will be named on the new endpoint, 
E.g. www.openml/org/api/?f=openml.data.get&data_id=1 becomes api.openml.org/v1/xml/data/1

Also note that previously, all parameters were attributes. In the new API, we'll make better use of REST:
* all GET functions: id parameter in path (taken from URL)
* all POST functions: parameter as attributes (as usual)
* all DELETE functions: id parameter in path

### Authentication
* Username/password authorization will be discontinued. API keys will be used instead.  
* api_key is passed as REST header parameter
* For demo and testing purposes, a read-only account (and key) can be created. They act like normal accounts, but won't write any data on the server. A special error message will be returned stating whether the request was successful (even though nothing will be written). To request a read-only account, create a normal account and email us to change it to read-only status.



### Mapping

Old                         | Method | New 
--------------------------- | ------ | ---------- 
openml.authenticate         | _      | Removed. User requests API key
openml.authenticate.check   | _      | Removed
openml.data                 | GET    | /data/list(/active)
                            | GET    | /data/list/tag/{tag} 
openml.data.description		| GET    | /data/{data_id}
openml.data.get			| GET    | /data/{data_id}
openml.data.delete		| DELETE | /data/{data_id}
openml.data.upload		| POST   | /data/<description_file, data_file>
openml.data.licences		| - | Removed
openml.data.features		| GET    | /data/features/{data_id}
openml.data.features.upload	| POST   | /data/features/<data_id,description_file>
openml.data.qualities		| GET    | /data/qualities/{data_id}
openml.data.qualities.list	| GET    | /data/qualities/list
openml.data.qualities.upload	| POST   | /data/qualities/<data_id,description_file>
openml.data.tag			| POST   | /data/tag/<data_id,tag>
openml.data.untag		| POST   | /data/untag/<data_id,tag>
openml.tasks			| GET    | /task/list(/task_type_id)
-				| GET    | /task/list/tag/{tag}
openml.task.get			| GET    | /task/{task_id}
openml.task.search		| GET    | /task/{task_id}
openml.task.tag			| POST   | /task/tag/<data_id,tag>
openml.task.untag		| POST   | /task/untag/<data_id,tag>
openml.task.delete		| DELETE | /task/{task_id}
openml.task.evaluations		| - | Removed
openml.task_type		| GET    | /tasktype/list
openml.task_type.get		| GET    | /tasktype/{task_id}
openml.task_type.search		| GET    | /tasktype/{task_id}
openml.flow.licences		| - | Removed
openml.flow.tag			| POST   | /flow/tag/<flow_id,tag>
openml.flow.untag		| POST   | /flow/untag/<flow_id,tag>
openml.flow.delete		| DELETE | /flow/{flow_id}
openml.flow.get			| GET    | /flow/{flow_id}
openml.implementation.upload	| POST   | /flow/<description, data_file>
openml.implementation.exists	| GET    | /flow/exists/{name,ext_version}
openml.implementation.owned	| GET    | /flow/owned
openml.runs			| GET    | /run/list/<setup_id, task_id, flow_id>
openml.run.get			| GET    | /run/{run_id}
openml.run.delete		| DELETE | /run/{run_id}
openml.run.upload		| POST   | /run/<description_file, [data_files]>
openml.run.tag			| POST   | /run/tag/<run_id,tag>
openml.run.untag		| POST   | /run/untag/<run_id,tag>
openml.run.evaluate		| POST   | /run/evaluate/<description_file>
openml.run.reset		| POST   | /run/reset/<run_id>
openml.setup.parameters		| GET    | /setup/{setup_id}
openml.setup.delete		| DELETE | /setup/{setup_id}
openml.setup.tag		| POST   | /setup/tag/<run_id,tag>
openml.setup.untag		| POST   | /setup/untag/<run_id,tag>
openml.estimationprocedure.get 	| GET  | /estimationprocedure/{proc_id}
openml.estimationprocedures 	| GET  | /estimationprocedure/list
openml.evaluationmeasures	| GET  | /evaluationmeasure/list
openml.file.upload		| POST | /file/<data_file>	
openml.job.get			| POST | /job/request/<workbench,task_type_id,public>
