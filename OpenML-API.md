# Overview
* [Getting a machine learning task](#gettask)
* [Getting a dataset](#getdata)
* [Getting an implementation](#getimpl)
* [Authenticate user](#auth)
* [Sharing a dataset](#sharedata)
* [Sharing an implementation](#shareimpl)
* [Sharing a run](#sharerun)
* [Checking an implementation](#checkimpl)

## <a id="gettask"></a> Getting a machine learning task
![task.search](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/expml.tasks.search.png)

The user wants the workbench to load a specific task. A task_id is sent to the API, which will return a task file, or an error if the task is unknown.

#### Service: [openml.tasks.search](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_tasks_search) 
Returns a task given a task_id. [Try it!](http://expdb.cs.kuleuven.be/expdb/api/?f=openml.tasks.search&task_id=1)

#### Returned file: [Task](https://raw.github.com/joaquinvanschoren/OpenML/master/XML/Schemas/task.xsd) 
A task defines exactly what input data is given to, and what output data is expected from the implementation. See the [XSD Schema](https://raw.github.com/joaquinvanschoren/OpenML/master/XML/Schemas/task.xsd) for details.

Example:
```xml
<oml:task xmlns:oml="http://open-ml.org/openml">
	<oml:task_id>1234</oml:task_id>
	<oml:task_type>Supervised Classification</oml:task_type>
	<oml:input name="source_data">
		<oml:data_set>
			<oml:data_set_id>1</oml:data_set_id>
			<oml:target_feature>class</oml:target_feature>
		</oml:data_set>
	</oml:input>
	<oml:input name="estimation_procedure">
		<oml:estimation_procedure>
		        <oml:type>cross-validation</oml:type>
			<oml:data_splits_id>1001</oml:data_splits_id>
			<oml:parameter name="number_repeats">2</oml:parameter>
			<oml:parameter name="number_folds">10</oml:parameter>
		</oml:estimation_procedure>
	</oml:input>
	<oml:input name="evaluation_measures">  
		<oml:evaluation_measures>
			<oml:evaluation_measure>predictive_accuracy</oml:evaluation_measure>
		</oml:evaluation_measures>
	</oml:input>
	<oml:output name="predictions">
		<oml:predictions>
			<oml:name>predictions</oml:name>
			<oml:format>ARFF</oml:format>
			<oml:feature name="repeat" type="integer" required="true"/>
			<oml:feature name="fold"   type="integer" required="true"/>
			<oml:feature name="row_id" type="string" required="true"/>
			<oml:feature name="prediction" type="string" required="true"/>
			<oml:feature name="confidence.classvalue" type="numeric" required="false"/>
		</oml:predictions>
	</oml:output>
</oml:task>
```

***

## <a id="getdata"></a> Getting a dataset
![data.description](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/expml.data.description.png)

Tasks contain input datasets which need to be downloaded. Sending the data_set_id to the API returns an XML file which describes the dataset. It also contains a url from which the data can be downloaded.

#### Service: [openml.data.description](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_data_description)
Returns a dataset description given a data_set_id. [Try it!](http://expdb.cs.kuleuven.be/expdb/api/?f=openml.data.description&data_id=1)

***

## <a id="getimpl"></a> Getting an implementation
![implementation.get](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/expml.implementation.get.png)
#### Service: [openml.implementation.get](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_implementation_get) 

***

## <a id="auth"></a> Authenticate User
![authenticate](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/expml.authenticate.png)
#### Service: [openml.authenticate](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_authenticate) 

***

## <a id="sharedata"></a> Sharing a dataset
![data.upload](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/expml.data.upload.png)
#### Service: [openml.data.upload](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_data_upload) 

***

## <a id="shareimple"></a> Sharing an implementation
![implementation.upload](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/expml.implementation.upload.png)
#### Service: [openml.implementation.upload](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_implementation_upload) 

***

## <a id="sharerun"></a> Sharing a run
![run.upload](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/expml.run.upload.png)
#### Service: [openml.run.upload](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_run_upload) 

***

## <a id="checkimpl"></a> Checking an implementation
![implementation.check](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/expml.implementation.check.png)
#### Service: [openml.implementation.check](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_implementation_check) 