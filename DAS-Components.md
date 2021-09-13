The DAS implementation is divided among many different GIT repositories. The DAS bootstrap (executed on all cluster nodes) clones these repositories into the local file system. The sources included in this reference release consist of all the sources used in executing the DAS, flattening references to code in different repositories into a single directory tree. This page summarizes the individual components found in this tree, marking those which constitute a separate GIT repository in the current DAS.

* `configs` contains default configuration files used by the DAS itself, as YAML files read by Python
* `das_framwework/ctools` (**repo**) common tools for working with Census data
* `das_framework` (**repo**) contains the general (read/protect/write) framework of the DAS engine 
* `programs/reader` contains readers for specific file formats; `programs/reader/cef_2020/` contains the readers used for processing files for the 2020 Decennial.
* `programs/python_dvs` contains code for the Data Vintaging System which tracks the provenance of source and generated data files.
* `programs/nodes` implements the classes for the geographic nodes constituting the internal representation of Census results
* `programs/queries` implements the DAS Query classes (especially DPQuery) which are the basic units of disclosure avoidance in the DAS
* `programs/engine` implements the Top-Down Algorithm (TDA) used for Decennial disclosure avoidance
* `programs/reader` reads input files (the CEF files and the geographic files) to generate the geographic tree representations for the TDA
