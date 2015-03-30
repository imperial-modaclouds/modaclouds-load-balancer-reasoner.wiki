Below is the brief introduction of the components of the MODAClouds Load Balancer. Please have a look at _**MODAClouds D6.5.2**_ deliverable for more details.

# Haproxy log data collector
In order to observer the change of the system, we develop a log file collector for Haproxy. This log
file collector continuously extracts meaningful information from the log based on a predefined regular
expression. Metrics like response time, arrival and departure timestamps, request type and session IDs
are particularly useful for the load balancing analysis to examine the processing requirement of each type
of request on different types of servers. The collected log will be sent to the Deterministic Data Analyzer
(DDA). The Haproxy log data collector is integrated into the [MODAClouds Data Collector](https://github.com/imperial-modaclouds/modaclouds-data-collectors).

# Haproxy specific demand estimation SDA
The logs collected from the Haproxy log data collector will be sent to the Haproxy specific demand
estimation SDA from the DDA for analysis. We have developed two Haproxy specific demand estimation
SDA to obtain the demands of different classes of users: Complete Information (CI) and Utilizationbased
Regression (UBR). The CI method requires both the arrival timestamps and departure timestamps
of each requests. The UBR, on the other hand, needs CPU utilization on the application server as well
as the throughput of the requests. The demands obtained from either SDA will be used by the Load
balancing adaptor to obtain the optimal weights for each end servers.

In particular, We obtain the demand of different classes of users by evaluating the requests they
send during one session. Here, we assume users will normally have a similar behaviour for sending the
requests. We achieve this by grouping the requests by the session IDs and examine if there are common
requests among different sessions.

The demands along with the other key information like the end server name set in Haproxy, think
time between request, total number of users, etc. are stored in a MATLAB .mat file. The path of the file
is configured as a parameter of the method. The Haproxy specific demand estimation SDA is integrated
into the MODAClouds SDA.

# Load balancing reasoner

The Load balancing reasoner is the core of the MODAClouds Load Balancer. It implements two load independent approaches,
optimization and heuristic algorithms, described in [1][2] to decide the optimal routing weights
for the weighted round robin policies to optimize system revenue. The optimization algorithm requires
more parameters than the heuristic one, including the total number of users running in the system and the
think time between them. These metrics could be approximated from the Haproxy logs. This algorithm
returns the optimal result. However, it does not scale for large systems. The heuristic algorithm is shown
to achieve near optimal results with only the demands for each class of users and servers. It has proved
to achieve good performance for large scale systems. The algorithm is shown to perform best in heavy
load.

The Load balancing reasoner also implements a load dependent algorithm for scenarios that the service demand vary with the number of active jobs on the server. A typical one is the multi-core servers. 

The Load balancing reasoner first reads the demands generated from the demand estimation SDA, then
does the analysis based on the information. Once the optimal weight is obtained from the algorithm, it
will update the new weights with a REST API to the Haproxy. The REST API exposes services allowing
adding/updating/removing frontend, backend, servers defined in Haproxy. The detailed service could be
found in [Haproxy Rest API](bitbucket.org/igabriel/pyhrapi).

[1] J. Anselmi and G. Casale, “Heavy-traffic revenue maximization in parallel multiclass queues,” Performance
Evaluation, vol. 70, no. 10, pp. 806–821, 2013.

[2] G. Casale, F. Kalo, J. F. P´erez, W. Wang, D. Ardagna, M. Ciavotta, and G. Iuhasz, “D6.4 run-time
adaptation policies,” 2014.
