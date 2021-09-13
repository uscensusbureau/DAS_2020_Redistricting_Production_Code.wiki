The DAS is a Python Spark (PySpark) application that runs on Amazon Web Services (AWS) Elastic Map Reduce (EMR). The DAS cluster employs a single Driver node and multiple Core nodes for both data storage and computation. Processing proceeds in parallel across the core nodes managed by the driver node and the EMR infrastructure. Inputs are provided and outputs are saved in AWS S3 at locations specified as part of the configuration of a given run of the DAS.

For the P.L. 94-171 redistricting data release, the inputs to the DAS consist of:
1. Decennial survey data as 52 CEFs (Census Edited Files), as described here.
2. Geographic data (GRF-C files) indicating geographic IDs in a hierarchy: nation, state, county, census tract, block group, and block.
3. A **strategy** consisting of:
    * a set of queries used to generate histograms and a privacy loss budget associated with each query at each geographic level.
    * a **query ordering** specifying the order in which queries are added to the optimization problem used to generate well-formed (non-negative integral) histogram counts.
    * a set of **invariants** and **constraints** which the output histograms (used to generate protected microdata) must satisfy.

The set of queries in the strategy constitute the **workload** for a particular DAS mission.

Before the DAS runs, the input CEFs and GRF-C are validated, checking the numeric ranges of CEF fields and that geographic locations referenced in the CEF are defined in the GRF-C data. Note that for the redistricting run, the DAS uses a subset of the CEF fields; other fields support other Census business processes.

For the PL94-171 redistricting data release, the DAS produces four privacy-protected microdata detail files (MDFs):
1. Individual Person microdata for the US
2. Individual Person microdata for Puerto Rico
3. Housing unit microdata for the US
4. Housing unit microdata for Puerto Rico

Each run also saves the query histograms for each geographic region (down to the block level) as noisy measurements for future use.
The TDA algorithm is run four times to generate the privacy-protected MDFs listed above. 

Each run shares the following steps:
1. The input files are combined to create an internal representation of the approximately 330 million people and 140 million households in the United States and its territories. 
2. For each geographic level and each region (node) within each level, each workload query is executed to produce a histogram counting the number of matching records for each combination of values for the variables in the query.
3. The counts in these histograms are then perturbed by applying a noise function based on the privacy loss budget associated with the query and geographic level. These perturbed histograms become the **noisy measurements** for the node.  The measurements usually include fractional and negative values and may not be internally consistent. This makes them unsuitable as the basis for conventional statistical tabulations.
4. To address this, the noisy measurements are _optimized_ to produce well-formed arithmetically consistent data which satisfies the designated invariants and constraints. This is done by translating the constraints into a complex linear system which is then solved by the Gurobi optimization library. In order to avoid certain kinds of bias, queries are added to the linear system in a particular order (which may vary across geographic levels) and solved in multiple passes.
5. The optimized measurements are then used to generate a set of records for the MDF (Microdata Detail File) which will be used to generate published tabulations.
6. These records are then written to S3 in the MDF format (and possibly others). The unoptimized noisy measurements are also saved for later release.
7. For tuning experiments, the output microdata may be compared against the original inputs to quantify their accuracy.

The injection of noise in Step 3 and the subsequent use of those noisy measurements in the remaining steps ensures that any derived products cannot be used to reliably reconstruct the information about any single individual's representation in the input data.

For the PL94-171 redistricting data release, the workload consisted of 10 queries (with 2,477 possible values) across about 6 million geographic regions at 6 levels (5 for Puerto Rico). Thus, the noisy measurements consist of roughly 18 million cells (This isn't quite right).

After the four MDF files have been generated, they are copied to AWS S3 together with the noisy measurements and other artifacts from the DAS run. These include configuration files, execution logs, and save application sources and libraries. The contents of this source release was extracted from these logs for the officially published P.L. 94-171 data run.


