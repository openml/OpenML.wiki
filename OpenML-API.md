### Getting a task
Use case: a user has queried the OpenML Website for tasks, and now wants the workbench to load a specific task.

![task.search](https://raw.github.com/joaquinvanschoren/OpenML/master/Documentation/api.tasks.search.png)

A task_id is sent to the [openml.tasks.search](http://expdb.cs.kuleuven.be/expdb/api/index.php#openml_tasks_search) service, which will return a task file, or an error if the task is unknown.

##### Task.XML 
A task defines exactly what input data is given to, and what output data is expected from the implementation. See the [XSD Schema](https://raw.github.com/joaquinvanschoren/OpenML/master/XML/Schemas/task.xsd).

Example:
```xml
<oml:task xmlns:oml="http://open-ml.org/openml">
	<oml:task_id>1234</oml:task_id>
	<oml:task_type>Supervised Classification</oml:task_type>
	<!-- <oml:parameter name="bla">...</oml:parameter> -->
	<oml:input name="source_data">
		<oml:data_set>
			<oml:data_set_id>1</oml:data_set_id>
			<oml:target_feature>class</oml:target_feature> <!-- can be more than 1 element -->
		</oml:data_set>
	</oml:input>
	<oml:input name="estimation_procedure">
		<oml:estimation_procedure>
		        <oml:type>cross-validation</oml:type>
			<oml:data_splits_id>1001</oml:data_splits_id>
			<oml:parameter name="number_repeats">2</oml:parameter>
			<oml:parameter name="number_folds">10</oml:parameter>
			<oml:parameter name="stratified_sampling">true</oml:parameter>
		</oml:estimation_procedure>
	</oml:input>
	<oml:input name="evaluation_measures">  
		<oml:evaluation_measures> <!-- in order of importance -->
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