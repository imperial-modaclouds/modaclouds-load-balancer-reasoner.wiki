# MODAClouds Load Balancer
The MODAClouds Load Balancer is a component for dispatching requests from end users to application servers following certain load balancing policies. The policies normally aim at minimizing the imbalance between different servers to improve system throughput or reduce response time. The MODAClouds Load Balancer is built upon [Haproxy](http://www.haproxy.org), which is popular open source load balancer, featuring dynamic adaptation at runtime according to system changes. This gives the MODAClouds platform the ability to cope with fluctuating system changes comparing just using Haproxy. In addition, we focus on the intra-cloud load balancing. 

In particular, the MODAClouds Load Balancer uses the Weighted Round Robin policy, which dispatches requests to each server in weighted portions and in circular order. At runtime, algorithms proposed in [1] are studied and implemented to change the weights of the servers to optimize the revenue of the system. The revenue could be defined as weighted throughput of different classes of users, where the revenue ratio are given in advance. The multi-class property is useful in real applications when the users have different privileges, e.g. golden, silver and bronze, which stand for different levels of services. Such levels of service can be formalised by means of service level agreements (SLAs). In this implementation, we assume there are two levels of services, i.e. gold and silver level.

In general, the MODAClouds Load Balancer contains several subcomponents:
* [Haproxy log data collector]

* Haproxy specific demand estimation Statistical Data Analyzer (SDA)

* Load balancing reasoner

## Haproxy log data collector
The Haproxy log data collector is integrated with the [MODAClouds Data Collector](https://github.com/imperial-modaclouds/modaclouds-data-collectors). Therefore the installation
and usage is the same as described in [5]. In particular, the configurations for the Haproxy log
collector requires the following parameters:
* logFileName: the full path of the Haproxy log file

* samplingTime: the period to parse the log file in seconds

[1]: J. Anselmi and G. Casale, “Heavy-traffic revenue maximization in parallel multiclass queues,” Perform. Eval., 70(10), 806-821, 2013.