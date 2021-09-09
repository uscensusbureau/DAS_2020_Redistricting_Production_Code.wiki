# Measurement

We use the term 'measurement' to describe a histogram over a set of variables in a sample. For instance, measuring the variable 'cenrace' for a particular county results in a histogram whose _values_ are any of the 63 Census race combinations and whose _counts_ are the number of individuals in the county who reported each particular combination of races. Compound queries indicate multiple variables and map combinations of particular values to the count of records with those values. For example, the query `cenrace x hispanic` has 126 possible values (hispanic has two values, either yes or no).

In the actual implementation, the execution of these queries uses a special kind of matrix multiplication which can be easily parallelized.

# Noise Injection

The results of these perturbations are noisy measurements which reflect the original data while provably protecting (with a certain probability) the details of the individuals (within a certain tolerance). However, the noisy measurements are not suitable for direct use in tabulation or analysis since they may be fractional or negative. 

# Rationalization

Rationalization applies a variety of processes to the noisy measurements in order to adjust their values to be appropriate for generating the microdata details used for tabulation and other further processing. Rationalization also ensures that particular invariants and constraints over the resulting data are satisfied.

The core of rationalization is mathematical optimization where the solution to a complex non-linear system provides adjusted values for cells in the noisy histogram. Some of the constraints embedded in the system are equality or inequality relations among:
1. variables which occur in multiple queries (e.g. the variable `cenrace` in the queries 'cenrace' (by itself) and `cenrace x isvotingage`)
2. the 'total' query and the sum of the counts for each of the values for the other queries
3. the counts in a query and the counts for the same query at a higher geographic level

Because the input to the rationalization process is already privacy protected and the process itself does not use the original data in any way, any output of the process will also be privacy protected.

# Microdata generation

Once the rationalized private histograms have been generated, they are used to generate a protected microdata file by enumerating the types of individuals in a region (geounit) and then adding records for each type. These records can then be used for conventional statistical tabulations.

