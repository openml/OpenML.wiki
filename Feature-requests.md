* Sort search results by the number of runs of each implementation/dataset

* Allow to upload models (next to predictions)

* Allow some (?) users to define new evaluations measures
  * We can do this, if we just forgot some (more or less) common ones
  * Some measures might depend on constants / parameters (Example: Cost matrix)
  * Perfect would be if users could define their own, small functions as a measure (in what language?? possibly very difficult to do)

* When classification and regression tasks run: Organize new task types in order of importance and simplicity to incorporate into the current OpenML API. 

* For academic work / papers: Many papers do not run a single workflow in their experiments, but multiple (think: comparison study). It would be great if these guys could cite a single URL / reference, where the code for these experiments and the results could be accessed. The elements to hold on the server would be: a) a couple of workflows (already ok), b) workflow results (currently ok), c) code for comparing / running them (currently not possible? upload of arbitrary code must be possible for this), d) a "unifying page" which provides link to a)-c) which one can cite.

* Evalulate whether XRFF is a better choice than ARFF for data
http://weka.wikispaces.com/XRFF

* Checksum on dataset versions: this is important if we allow OpenML to reference datasets stored in other dataset repositories, or on people's webpages (this possibility seems to be really important for some people). In those cases, a checksum should be stored, so that OpenML can check whether the dataset hasn't changed. If it does change, a new version should be registered.

* Benchmark user's hardware. I don't believe we can really offer runtime comparisons since experiments happen on a user's machine. However, for data mining challenges it is often the case that the user benchmarks his own system so that the runtimes can more or less be compared with those of others. Such a benchmark is a simple small program that stress-tests the user's machine.

* Connect to Linked Open Data. OpenML aims to be an open science platform. Thus, it makes perfect sense to also publish its data as Linked Open Data (i.e. as RDF tuples). We could then connect it to the existing pool of linked open data. This one seems really important scientifically.

* Be clear about what size of datasets can be uploaded on the website. In case we cannot store it, a mechanism should be available to store it elsewhere, e.g. on mldata.

* More interfaces on the website for typical queries. Right now these are 'advanced queries'. It would be nice if some of those are also available through a webform. E.g., to build learning curves by selecting algorithms from a list, etc...

* Support for graph data, e.g. gspan. Integration with PubChem would be very useful.

* Allow users to set a 'study' or 'project'. All results will then be linked to that project.

