The Disclosure Avoidance System (DAS) makes use of high performance computing to process information about the estimated 330 million individuals and 140 million households collected by the Decennial Census in 2020. The DAS is implemented in Python using the PySpark parallel computing library powered by Amazon's Elastic Map Reduce (EMR) service. The EMR service launches a compute cluster consisting of a single driver node and a variable number (2-100) of core nodes. 

Currently, EMR nodes are provisioned with 96 CPU cores, 768GB of RAM, and 4TB of disk space (Amazon instance types `r5.24xlarge` or `r4d.24xlarge`).

The EMR configuration is divided into three components: node configuration, Spark configuration, and Java configuration. These rely on files and scripts fetched from Amazon S3.

Node configuration consists of a sequence of six DAS bootstrap scripts applied to the nodes launched from the standard AWS EMR instance image which do the following:
  * install and update certificates
  * download DAS software from S3 and install the necessary DAS components, Python libraries, and software tools on each node
  * install and configure security software and perform hardening on the operating system
  * configure necessary cluster permissions and keys and start required servers and daemons
  * set up the license configuration for the Gurobi optimizer
  * apply other DAS-specific node settings.

The bootstrap configuration file can be found in `/etc/profile.d/census_das.sh` where it can be included by shell or Python scripts.

In order to run reliably, we've found it necessary to modify some of the default Java configurations used by EMR. These can be found...
