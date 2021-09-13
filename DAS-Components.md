The DAS implementation is divided among many different GIT repositories. The DAS bootstrap (executed on all cluster nodes) clones these repositories into the local file system. The sources included in this reference release consist of all the sources used in executing the DAS, flattening references to code in different repositories into a single directory tree. This page summarizes the individual components found in this tree, marking those which constitute a separate GIT repository in the current DAS.

* `configs` contains default configuration files used by the DAS itself, as YAML files read by Python
* `das_framwework/ctools` (**repo**) common tools for working with Census data
* `das_framework` (**repo**) contains the general (read/protect/write) framework of the DAS engine 
* `programs/nodes` implements the classes for the geographic nodes constituting the internal representation of Census results
* `programs/geographic_spines` implements the representation of the geographic hierarchy used by the Top-Down Algorithm (TDA)
* `programs/queries` implements the DAS Query classes (especially DPQuery) which are the basic units of disclosure avoidance in the DAS
* `programs/optimization` implements code to optimize noisy measurements (using the Gurobi solver) into a form for generating microdata detail files
* `programs/invariants` implements the representation of invariants used in the optimization process
* `programs/constraints` implements the various constraints applied during the optimization process for different Census products
* `programs/engine` implements the Top-Down Algorithm (TDA) used for Decennial disclosure avoidance
* `programs/reader` reads input files (the CEF files and the geographic files) to generate the geographic tree representations for the TDA
* `programs/writers` generates output MDF files from the privacy protected and optimized geounit summaries
* `programs/python_dvs` contains code for the Data Vintaging System which tracks the provenance of source and generated data files
