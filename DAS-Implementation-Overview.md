The DAS is a Python Spark (PySpark) application that runs on Amazon Web Services (AWS) Elastic Map Reduce (EMR). The DAS cluster employs a single Driver node and multiple Core nodes for both data storage and computation. Processing proceeds in parallel across the core nodes managed by the driver node and the EMR infrastructure. Inputs are provided and outputs are saved in AWS S3 at locations specified as part of the configuration of a given run of the DAS.

For the P.L. 94-171 redistricting data release, the inputs to the DAS consist of:
1. Decennial survey data as 52 CEFs (Census Edited Files), as described here.
2. Geographic data (GRF-C files) indicating geographic IDs in a hierarchy: nation, state, county, etc.
3. A **strategy** consisting of:
    * a set of queries used to generate histograms and a privacy loss budget associated with each query at each geographic level.
    * a **query ordering** specifying the order in which queries are added to the optimization problem used to generate well-formed (non-negative integral) histogram counts.
    * a set of **invariants** and **constraints** which the output histograms must satisfy.

The set of queries in the strategy constitute the workload for a particular DAS mission.

Before the TDA runs, the input CEFs and GRF-C are validated, checking the numeric ranges of CEF fields and that geographic locations referenced in the CEF are defined in the GRF-C data. Note that for the redistricting run, the DAS uses a subset of the CEF fields (the other fields support other Census business processes.

For the PL94-171 redistricting data release, the DAS produces four privacy-protected microdata detail files (MDFs):
1. Individual Person microdata for the US
2. Individual Person microdata for Puerto Rico
3. Housing unit microdata for the US
4. Housing unit microdata for Puerto Rico

Each run also saves the query histograms for each geographic region (down to the block level) as noisy measurements for future use.
The TDA algorithm is run four times to generate the privacy-protected MDFs listed above. 
Each run shares the following steps (where the results of  steps 1 & 2 can be reused across runs).

1. The input files are combined to create an internal representation of the approximately 330 million people and 140 million households in the United States and its territories. 
2. For each geographic level and each region (node) within each level, each workload query is executed to produce a histogram whose counts are then perturbed based on the privacy loss budget associated with the query and geographic level. These are the noisy measurements for the node.
3. The noisy measurements are then used to generate microdata for the output MDF files which are consistent with both the specified invariants and the microdata generated at previous levels of the geographic hierarchy. This is done by translating the constraints into a complex linear system which is then solved by the Gurobi optimization library. In order to avoid certain kinds of bias,  queries are optimized in several passes with specific orderings. These are the query orderings specified above and may differ across geographic levels.
4. The output microdata are then analyzed and validated by comparing them against the original input data in order to quantify their accuracy and to check that the required invariants and other constraints  still hold.

For the PL94-171 redistricting data release, the workload consisted of 10 queries (with 1,078 possible values not right) across 100,000 geographic regions at 7 levels. Thus, the noisy measurements were 

After the four MDF files have been generated, they are copied to AWS S3 together with the noisy measurements and other artifacts from the DAS run. These include configuration files, execution logs, and save application sources and libraries.


