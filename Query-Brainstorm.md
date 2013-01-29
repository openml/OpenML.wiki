Queries we may want to support:

***

* show me all tasks on a data set whose name roughly matches to "Sonar".
results should be presented on the web page in a table including:
- name of data set
- some characteristics of the data set (so i can see it is the right one indeed)
- resampling metod
- eval measure
- # already available runs / results
- link to detailed page of the task / dataset

***

* show me all results on task id = 123

a) show this on the web page
- name of implementation
- used tool
- mean value for all scores computed (maybe i want to restrict this)
-link to details page of run / implemenatation

b) return ids of runs / predictions / list of server computed scores so i can download them in R and analysze them myself

***

3) give me all tasks / datasets where e.g.
- supervised classification
- 10 fold CV
- no categorical features
- < 1000 obs
- accuracy should be optimized

***

* find the datasets D1..Dn in OpenML that are "similar" to my particular dataset D0. Now I don't the "good" way to decide "similarity" between two datasets, I expect OpenML to give me some guidance. More specifically, e.g. show some statistical properties of my dataset as well as the datasets in OpenML, and let me decide what are the datasets that are similar (or comparable) to my dataset. (or even better, OpenML automatically recommends datasets to me. Come to think of this, it would be even better to directly recommend implementations to me, but these are just after thoughts.)

***

* having identified the similar/comparable datasets D1..Dn in OpenML, I want to see, in OpenML, which are the good implementations on D1..Dn according to the measures of my choice or all the measures.

***

* after 2), I should be able to pick out "good" implementations, and I click upon some of those implementation links to retrieve their binaries or source code and readme file, etc. and start using them.

***

