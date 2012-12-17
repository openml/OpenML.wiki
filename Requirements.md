# Requirements for the OpenML Database and API

## Scope
The goal of OpenML is to share workflows (or individual algorithm implementations) and _runs_ of those workflows, in such a way that these runs can easily be reproduced and verified by others. Sharing workflows happens in a semi-structured way, consisting of exact tool-specific representations, as well as general text-based descriptions of the workflows (which will be used for searching). Sharing runs works in a controlled fashion, in which users download completely defined _tasks_ which must be run locally and for which predictions must be returned to the system. These tasks include exact train and test sets so that results from different workflows/algorithms can be computed on the server, and thus compared with others. 

In effect, OpenML turns experimentation into a data mining challenge. However, we do not hide the test sets. Thus, people can always 'cheat' (or simply make mistakes), but this should be clear from the actual workflows, and there will be 'peer review', in the sense that others will be able to up/downvote submitted workflows.

The semi-structured way of sharing workflows only allows comparison on the workflow/algorithm implementation level, not on parameter level or general algorithm level, since it is currently too hard to map algorithms or parameters to unique descriptors. Still, parameter variations (e.g. parameter sweeps) can still be expressed as additional 'workflow settings' in a run. For a given workflow/algorithm/program, it will still be possible to retrieve those settings. Also, general algorithm names can be queried through the textual descriptions, but there is no one-to-one mapping between implementations and general algorithm names.

## Data/Task scope
**DataSet** can be
* plain tables (ARFF)
    * target class(es), positive class part of task description
    * specify the ID (not supported by Arff)
    * NAs encoding, Dates, Sparse mode (supported by Arff)
* time series data (future work)
* graph structured data (future work)
* document collections (future work)
* images (future work)
* video (future work)
* audio (future work)
* HDF5 data: https://mldata.org/about/hdf5/ (see MLdata)

**Supported Machine Learning Tasks:**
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

### Clientside actions
Two-stage download
* Search/download tasks (for now, through GUI on website which returns ids)
* Automatic data download based on task (simply download data referenced by url in the task)

Two-stage upload:
* Register/upload workflow description if new
* Upload Run: Predictions + WorkflowID + WFsettings + TaskID

### Services to be implemented
**findTask(constraints)**: Client submits a list of constraints (e.g. dataset, evaluation metric, task,...). Server returns all id's for tasks that meet those constraints. In first prototypes, id's can/should be retrieved using a form on the website. 

**getTask(taskID)**: Client wants to retrieve the task belonging to a certain ID. Server returns an XML file with the complete task.

**registerWorkflow(workflowDescription)**: Client wants to register a new workflow and uploads its description. This can be a .zip file and an associated textual description. Server does basic checks and returns a workflow ID. Possibly, the workflow is already registered, in that case simply the ID is returned.

**submitRun(Predictions,workflowID,workflowSetting,taskID)**: Client uploads the predictions obtained for a given task, together with the workflowID and optionally additional workflow settings (e.g. parameter settings). Server computes evaluation measures stated in the task file and returns the computed scores. If no scores are requested, simply acknowledge receipt.

**submitScores(Scores,workflowID,workflowSetting,taskID)**: Client uploads locally computed scores (e.g., for new evaluation measures not yet supported by system). Server acknowledges receipt. Marked as future work.

### Files to be generated
**Server side:**
* Data (ARFF), metadata (XML)
* Tasks (XML): filled in task schema (+ property values) + repeats and folds (rowID sets)

**Client side:**
* Formal workflow description: tool-specific, as single file (e.g. .zip archive)
* Textual workflow description: user comments + auto-generated list of components (nodes/operators/modules) and textual descriptions thereof (glossaries, help pages, papers).
* Predictions (ARFF): predictions for each instance, marked by repeat/fold, plus class confidences if appropriate
* Scores (?): not decided yet how to do this

## Types of Data Sets
**DataSetDescription** (meta-file) contains
* title, author, description, etc. (Dublin Core)
* link to DataSet (URI) - either on OpenML server or MLData or ...
* licence
* default target column(s), can be overruled by task
* columnNr that holds the row-ids (or [auto], extra column is added numbering rows in current order)
* MD5 checksum



# Task Schema
Stored as XSD, shown in GUI for editing by user (website form or workbench view)
* Target Column(s)
* Preferred performance measure (e.g. accuracy, AUC), Maybe multiple ones (-> Multi-Criteria scenario)
* Resampling method (at least for supervised): CV, Hold out, Subsampling
* What should be predicted: labels, probabilities, scores, multi-labels, real-valued
* Custom Annotation/Properties
Should have recommended settings (defaults) depending on the dataset


Workflow description:
* Tool-specific representation
* Free text description of workflow, structured by operators

# Proposed Data Structure
TaskTemplates define what you want to do (prediction, clustering, …)
free text description
linked data sets of different roles (training data, test data, x-val partition)
properties from fixed but extensible vocabulary:
task type (see above)
validation method (x-validation, holdout set, …)
performance metric (accuracy, precision, …)
custom properties (=key-value-pairs)? -> e.g. target column
later, properties may have dependencies (number of folds only relevant if validation method is x-validation; cost matrix only if using cost-sensitive performance metric)
tags
Properties are typed (numeric, boolean, strings, categorical)
Tasks assign values to the properties and data links of Task Templates
A Workflow solves a Task and has:
reference to Task, where the Task can be anonymous, in which case only a TaskTemplate is picked and values are assigned to the properties
Dublin core meta data (author, …)
workflow in native representation of the tool that generated it
What is actually a workflow in R?
list of operations that can be used for searching (“operators”, “nodes”, whatsoever) and parameters; use native names as used by the tool (with namespace); may have mapping (“J48” is a “DecisionTree” is a “ClassificationAlgorithm” if someone is willing to set up this ontology; part of that exists); alternative: full ExpML representation;
license from a predefined list, creative commons etc.
further links to publications etc.
user data: can be anything; uninterpreted by the system but available for retrieval
Workflow dump: dumped text
Workflow meta-data (optional)
list of operators
per operator, parameter settings
Runs are attached to a Workflow; runs can be executions of the entire workflow at top level or at sub-levels of workflows, e.g. at data set loop level, x-val fold level, etc.
changed parameters: for each parameter that has changed in the run as compared to the original Workflow, a triple <operator-identifier, parameter-key, parameter-value>.
inputs (data ids with reference to data link roles as defined in the picked task)
results (data ids with reference to data link roles as defined in the picked task)
prediction data set (stored in the same way as other data sets; need data format to identify columns with class confidences)
performance metrics (values with fixed vocabulary, e.g. “accuracy”, “f-measure”, …)
two scenarios
Parameter-free workflow, only dataset changes (comparable results) 
Parameter-variation study, user is allowed to (optimistic results)
Controlled experimentation

Data downloaded from server has id
Task contains target columns, preferred evaluation measures
Id is used to retrieve train/test splits based on selected evaluation method
Evaluation measure can be selected from a list (10xCV, 10x10CV, LoO,...) or user can define her own train/test splits
Predictions are uploaded to server, linked to row-id
Predictions are linked to workflow
User adds specific node/operator to workflow to run controlled experimentation
Upload

Upload predictions
Upload evaluations computed by workbench -> for unstandard evaluations (option)
Upload native workflow representation + list of ‘components’ + which is the learner + comment field?
Native representations: Rcode+Rveriosn,packages,packageVersions, packagesLoaded
Components: Nodes/Operators/WekaClassifiers/Rpackages (+Luis)

Webinterface

User can deprecate/delete old workflows
Free text search -> returns “experiments” -> workflows + resultfiles
Text keyword -> search for workflows that mention those keywords (fuzzy matching - Lucene), see RSeek


Webservices
download dataset meta-data(data_id)
upload dataset
upload algorithm/workflow
upload results


Tomorrow
* use case check: what interesting stuff can we do, what’s not possible
* finish data format
* task template
* web services specification


Metrics we want to measure

Regression
(R)MSE,
MAE 
R^2

Classification
Acc, ErrRate
AUC
TPR, TNR, FNR, etc
F1, G-mean
Balanced Err = Mean Class Error
Mean Cost / Gain (Depending on Matrix)