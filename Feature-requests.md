* Allow to upload models (next to predictions)

* Allow some (?) users to define new evaluations measures
  * We can do this, if we just forgot some (more or less) common ones
  * Some measures might depend on constants / parameters (Example: Cost matrix)
  * Perfect would be if users could define their own, small functions as a measure (in what language?? possibly very difficult to do)


* When classification and regression tasks run: Organize new task types in order of importance and simplicity to incorporate into the current OpenML API. 

* For academic work / papers: Many papers do not run a single workflow in their experiments, but multiple (think: comparison study). It would be great if these guys could cite a single URL / reference, where the code for these experiments and the results could be accessed. The elements to hold on the server would be: a) a couple of workflows (already ok), b) workflow results (currently ok), c) code for comparing / running them (currently not possible? upload of arbitrary code must be possible for this), d) a "unifying page" which provides link to a)-c) which one can cite.

* Evalulate whether XRFF is a better choice than ARFF for data
http://weka.wikispaces.com/XRFF