# Requirements for the OpenML Database and API

## Scope
OpenML is a platform that allows machine learning researchers and practitioners to share their workflows and programs (in short, **implementations**(?)) with the community, as well as the results of **runs** of those implementations, in such a way that these results can easily be reproduced and verified by others. 

Implementations are shared by uploading two files. The first is a simple archive (e.g. a ZIP archive), containing source code or formal workflow descriptions. This should allow others to rerun the implementation. The second is an associated meta-data file. This contains author and versioning information, as well as textual descriptions of what the implementation does, and optionally descriptions of any subcomponents (e.g. workflow components) or parameter settings. 

Sharing runs works in a controlled fashion. Users can define **tasks** through a template (or simply download existing tasks). A task defines all input data, parameter settings and expected output data. A run should read this task and return the output data. For certain task types, we provide additional support by storing the results in an organised way so that they can be queried.

For instance, for predictive classification, exact train- and test sets are given as input data and predictions are expected as output data. In addition to storing these predictions, we also calculate evaluation measures on them which are stored for future querying.

OpenML thus allows people to set tasks, and challenge others to find novel/better ways of addressing that task. The goal here is to engender collaboration and open research. It should also be possible for people to comment on the work of others (peer review). 

It will be possible for users to query for implementations (using keywords), retrieve all workflows that ran on the same tasks and their results, and (for some task types) compare the results of those runs.

### Data scope
**Current**
* plain tables (ARFF)
    * target class(es), positive class part of task description
    * specify the ID (not supported by Arff)
    * NAs encoding, Dates, Sparse mode (supported by Arff)

**Future**
* time series data
* graph structured data
* document collections
* images
* video
* audio
* HDF5 data: https://mldata.org/about/hdf5/ (see MLdata)

### Task scope
**Current**
* Regression
* Classification (Multiclass / Multi-Label)

**Later:**
* Time Series classification
* Time Series Regression
* Times Series Forecasting
* Clustering
* Recommendation
* Stream Mining
* Survival Analysis
* High-Dimensional Data (e.g. GeneExpression / MicroArray), extra because guys are interested in relevant Features more than prediction -- Feature Selection not yet supported
* Semi-Supervised
* Text Mining


## Overview
![OpenML services](http://expdb.cs.kuleuven.be/expdb/OpenMLservices.png)

### Client-side actions
Two-stage download
* Search/download tasks (for now, through GUI on website which returns ids)
* Automatic data download based on task (simply download data referenced by url in the task)

Two-stage upload:
* Register workflow description if new
* Upload Run: Predictions + WorkflowID + WFsettings + TaskID

### Server-side services to be implemented
* **findTask(constraints)**: Client submits a list of constraints (e.g. dataset, evaluation metric, task,...). Server returns all id's for tasks that meet those constraints. In first prototypes, id's can/should be retrieved using a form on the website. 

* **getTask(taskID)**: Client wants to retrieve the task belonging to a certain ID. Server returns an XML file with the complete task.

* **registerWorkflow(workflowImplementation, workflowDescription)**: Client wants to register a new workflow and uploads its description. This can be a .zip file and an associated textual description. Server does basic checks and returns a workflow ID. Possibly, the workflow is already registered, in that case simply the ID is returned.

* **submitRun(Predictions,RunDescription)**: Client uploads the predictions obtained for a given task, together with the workflowID and optionally additional workflow settings (e.g. parameter settings). Server computes evaluation measures stated in the task file and returns the computed scores. If no scores are requested, simply acknowledge receipt.

* **submitScores(Scores,RunDescription)**: Client uploads locally computed scores (e.g., for new evaluation measures not yet supported by system). Server acknowledges receipt. Marked as future work.

### Operations on web-site
* **Register new dataset**: User fills in form with meta-data and uploads file. Website stores it and returns id/url.
* **Search workflows**: User types search query with textual keywords (searches text dumps and/or tags). Based on fuzzy matching, Apache Lucene? Similar to Rseek?
* **Compare workflows**: Simple comparison feature that compares implementations on different datasets.
* **Find tasks**: User defines constraints (e.g. dataset, evaluation measures,...), Website returns ID's of matching tasks. This may involve generating tasks on the fly (e.g. if no task for that dataset is defined).
* **Vote workflow**: User upvotes/downvotes workflow.
* **Deprecate workflow**: Author of workflow deprecates/deletes his/her workflows (e.g. because of critical bugs).

### Initial set of evaluation measures
**Regression**
* mean_squared_error
* root_mean_squared_error
* mean_absolute_error
* r_squared

**Classification**
* predictive_accuracy
* error_rate
* area_under_ROC_curve
* true_positive_rate
* true_negative_rate
* false_positive_rate
* false_negative_rate
* confusion_matrix -> define format
* f_measure
* g_mean
* balanced_error (Mean Class Error)
* mean_cost, mean_gain (Depending on Cost Matrix)

## Files to be generated
**Server side:**
* Data (ARFF), metadata (XML)
* Tasks (XML): filled in task schema (+ property values) + repeats and folds (rowID sets)

**Client side:**
* Workflow implementation: tool-specific formal workflow description, as single file (e.g. .zip archive)
* Workflow description: user comments + auto-generated list of components (nodes/operators/modules) and textual descriptions thereof (glossaries, help pages, papers).
* Predictions (ARFF): predictions for each instance, marked by repeat/fold, plus class confidences if appropriate
* Scores (?): future work, not decided yet how to do this

## Data exchange formats
Example files are available in the github repository
### DataSetDescription (a.k.a. dataset meta-data) - XML file
* title, author, description, etc. (Dublin Core)
* link to DataSet (URI) - either on OpenML server or MLData or ...
* licence
* default target column(s), can be overruled by task
* columnNr that holds the row-ids (or [auto], extra column is added numbering rows in current order)
* MD5 checksum

### TaskSchema (a.k.a. task template) - XSD file
Defines what you want to do / the 'challenge' to be answered. Shown in some GUI for editing by user (website form or workbench view). Should have recommended settings (defaults) depending on the dataset.
* Description (free text, explains what the task is for)
* Target Column(s)
* Task type (fixed but extensible)
* Preferred performance measures (e.g. accuracy, AUC), maybe Multi-Criteria measures (fixed but extensible)
* Resampling method (at least for supervised): CV, Hold out, Subsampling (fixed but extensible)
* What should be predicted: labels, probabilities, scores, multi-labels, real-valued (fixed but extensible)
* Custom Annotation/Properties (e.g. cost matrix, future work)
* Tags

### Task - XML file
* Same structure as task schema, with values assigned to all properties
* Dataset url
* Repeats/Folds (row-id lists) - also store on server with url (linked data)?
 
### Workflow implementation - ZIP file
Tool-specific (native) representation (workflow/script/program)
Needs to be defined for R: Rcode+Rversion,packages,packageVersions,packagesLoaded?

### Workflow description - XML file
* Dublin core meta data (author, ...)
* Version numbers
* Dependencies
* Licence (fixed but extensible)
* Link to publication
* User description (uninterpreted)
* List of operators/nodes, with:
    * Operator name, version
    * Textual descriptions (glossaries, help pages)
    * List of parameter settings (optional, native parameter names)
    * Mapping to ontology (optional, if mapping exists)

### Run meta-data - XML file
* Link to predictions file
* task id
* workflow id
* changed parameters: for each parameter that has changed in the run as compared to the original Workflow, a triple <operator-identifier, parameter-key, parameter-value>
* Scenario: controlled (comparable results, test sets not touched before evaluation) or free (user can use data as she sees fit, results not comparable).

### Dataset - ARFF file
* ARFF description of the dataset
* In comments: dataset id
* Always indicate NA's encoding, Dates, Sparse mode

### Predictions - ARFF file
* In comments: task id
* Pre-defined columns for repeats, folds, row_id, predictions per target (class or numeric value), class confidences per class

### Scores - ARFF/XML file
* Not defined yet
* performance metrics (values with fixed vocabulary, e.g. “accuracy”, “f-measure”, ...)

## Naming convention
All named entities are named using lowercase_underscore