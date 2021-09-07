# Reading

# Measurement

We use the term 'measurement' to describe a histogram over a set of variables in a sample. For instance, measuring the variable 'sex' for a particular county results in a histogram whose _values _are either 'M' or 'F' (or their integer encodings) and whose _counts _are the number of individuals in the county who reported their sex with the corresponding value.

# Noise Injection

The results of these perturbations are noisy measurements which reflect the original data while provably protecting (with a certain probability) the details of the individuals (within a certain tolerance). However, the noisy measurements are not suitable for direct use in tabulation or analysis since they may be fractional or negative. 

# Reconstruction

Reconstruction applies a variety of processes to the noisy measurements in order to adjust their values to be appropriate for generating the microdata details used for tabulation and other further processing. Reconstruction also ensures that particular invariants and constraints over the resulting data are satisified.

The core of reconstruction is mathematical optimization where the solution to a complex linear system provides adjusted values for cells in the noisy histogram. This is combined with rounding and least-squares minimization to yield a set of values suitable for synthesizing the output microdata.

Because the input to the reconstruction process is already privacy protected and the process itself does not use the original data in any way, any output of the process will also be privacy protected.

# Synthesis

Once reconstructed privacy protected histograms have been generated, they are used to synthesize a protected microdata file which can be used to generate tabulations and other data products.

# Writing

# Saving & Cleanup
