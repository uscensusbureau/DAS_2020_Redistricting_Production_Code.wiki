The Disclosure Avoidance System (DAS) makes use of high performance computing to process information about the estimated 330 million individuals and 140 million households collected by the Decennial Census in 2020. The DAS is implemented in Python using the PySpark parallel computing library powered by Amazon's Elastic Map Reduce (EMR) service. The EMR service launches a compute cluster consisting of a single driver node and a variable number (2-100) of core nodes. 

Currently, EMR nodes are provisioned with 96 CPU cores, 768GB of RAM, and 4TB of disk space.

The EMR configuration is divided into three components: node configuration, Spark configuration, and Java configuration.

Node configuration consists of a sequence of bootstrap scripts applied to the nodes launched from the standard AWS EMR instance image. It consists of:
1. a hardening script provided by the TI Cloud Engineering team
2. a software setup script provided by the DAS team which:
  * installs the necessary DAS components, libraries, and software tools
  * configures necessary cluster permissions and keys
  * sets up the license configuration for the Gurobi optimizer
  * applies other DAS-specific node settings.

The Spark configuration script is found in:

In order to run reliably, we've found it necessary to modify some of the default Java configurations used by EMR. These can be found...
