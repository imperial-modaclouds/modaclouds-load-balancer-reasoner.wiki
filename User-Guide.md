# Haproxy log data collector
The Haproxy log data collector is integrated with the [MODAClouds Data Collector](https://github.com/imperial-modaclouds/modaclouds-data-collectors/wiki). Therefore the installation
and usage is the same as described in Data Collector. In particular, the configurations for the Haproxy log
collector requires the following parameters:

* logFileName: the full path of the Haproxy log file

* samplingTime: the period to parse the log file in seconds

# Haproxy specific demand estimation SDA
The Haproxy specific demand estimation SDA is integrated with the [MODAClouds SDA](https://github.com/imperial-modaclouds/modaclouds-sda). Therefore the
installation and usage is the same as described in SDA. The two algorithms implemented in the SDA are
called EstimationCIHaproxy and EstimationUBRHaproxy. The parameters of both method are similar
as the EstimationCI and EstimationUBR introduced in the SDA except they need one addition parameter to
specify the path of the .mat file. In addition, the EstimationUBRHaproxy requires the CPU utilization on
all the application servers specified in Haproxy.

# Load balancing reasoner
The Load balancing reasoner is contained in the MATLAB Compiler Runtime (MCR) as the MODAClouds
SDA. The MCR is a royalty-free container and no MATLAB license is required to execute it. It
requires the following parameters:

* path: the path to the .mat file dumped from the MODAClouds SDA

* haproxyIPGold: the IP address of the Haproxy for gold level users

* frontendNameGold: The name of the frontend defined in Haproxy for gold level users

* haproxyIPSilver: the IP address of the Haproxy for silver level users

* frontendNameSilver: the name of the frontend defined in Haproxy for silver level users

* revenue: the revenue ratio for each level of users

* algorithm: the algorithm used to find the optimal weights of Weighted round robin policy

* period: the period to run the Load balancing reasoner