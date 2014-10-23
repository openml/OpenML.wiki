This page defines a minimal standard to adhere in programming APIs.

## Configuration file ##

The configuration file resides in a directory `.openml` in the home directory of the user and is called config. It consists of `key = value` pairs which are seperated by newlines. The following keys are defined:

  * username
  * password
  * server
  * verbosity:
    * 0: normal output
    * 1: info output
    * 2: debug output
  * cachedir:
    * if not given, will default to `$HOME/.openml/cache`

## Caching ##

### Cache invalidation ###

All parts of the entities which affect experiments are immutable. The entities dataset and task have a flag `status` which tells the user whether they can be used safely.

### File structure ###

Caching should be implemented for

  * datasets
  * tasks
  * splits

and further entities might follow in the future. The cache directory `$cache` should be specified by the user when invoking the API. The structure in the cache directory should be as following:

  * One directory per entity type:
    * `$cache/datasets`
    * `$cache/tasks`
    * `$cache/splits`
  * For every dataset there is an extra directory for which the name is the dataset id, e.g. `$cache/datasets/2` for the dataset anneal.ORIG
    * The dataset should be called `dataset.arff`
    * Every other file should be named by the API call which was used to obtain it. The XML returned by invoking `openml.data.qualities` should therefore be called qualities.xml.
  * For every task there is an extra directory for which the name is the task id, e.g. `$cache/tasks/1`
    * Every file should be named by the API call which was used to obtain it. The XML returned by invoking `openml.data.qualities` should therefore be called qualities.xml.
  * For every task there is an extra directory for the accompanied split for which the name is the task id, e.g. `$cache/splits/1` for the split files for the task with id 1. %i.arff