# Requirements for the OpenML Database and API

## Scope
The goal of OpenML is to share workflows (or individual algorithm implementations) and _runs_ of those workflows, in such a way that these runs can easily be reproduced and verified by others. Sharing workflows happens in a semi-structured way, consisting of exact tool-specific representations, as well as general text-based descriptions of the workflows (which will be used for searching). Sharing runs works in a controlled fashion, in which users download completely defined _tasks_ which must be run locally and for which predictions must be returned to the system. These tasks include exact train and test sets so that results from different workflows/algorithms can be computed on the server, and thus compared with others. 

In effect, OpenML turns experimentation into a data mining challenge. However, we do not hide the test sets. Thus, people can always 'cheat' (or simply make mistakes), but this should be clear from the actual workflows, and there will be 'peer review', in the sense that others will be able to up/downvote submitted workflows.

The semi-structured way of sharing workflows only allows comparison on the workflow/algorithm implementation level, not on parameter level or general algorithm level, since it is currently too hard to map algorithms or parameters to unique descriptors. Still, parameter variations (e.g. parameter sweeps) can still be expressed as additional 'workflow settings' in a run. For a given workflow/algorithm/program, it will still be possible to retrieve those settings. Also, general algorithm names can be queried through the textual descriptions, but there is no one-to-one mapping between implementations and general algorithm names.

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