# MODAClouds Load Balancer Reasoner
The MODAClouds Load Balancer Reasoner is a component of the MODAClouds Load Balancer, which dispatches requests from end users to application servers following certain load balancing policies. The policies normally aim at minimizing the imbalance between different servers to improve system throughput or reduce response time. The MODAClouds Load Balancer is built upon [Haproxy](http://www.haproxy.org), which is popular open source load balancer, featuring dynamic adaptation at runtime according to system changes. This gives the MODAClouds platform the ability to cope with fluctuating system changes comparing just using Haproxy. In addition, we focus on the intra-cloud load balancing. 

In particular, the MODAClouds Load Balancer uses the Weighted Round Robin policy, which dispatches requests to each server in weighted portions and in circular order. At runtime, algorithms proposed in [1] are studied and implemented to change the weights of the servers to optimize the revenue of the system. The revenue could be defined as weighted throughput of different classes of users, where the revenue ratio are given in advance. The multi-class property is useful in real applications when the users have different privileges, e.g. golden, silver and bronze, which stand for different levels of services. Such levels of service can be formalised by means of service level agreements (SLAs). In this implementation, we assume there are two levels of services, i.e. gold and silver level.

In general, the MODAClouds Load Balancer contains several subcomponents:
* Haproxy log data collector

* Haproxy specific demand estimation Statistical Data Analyzer (SDA)

* Load balancing reasoner

These wiki pages may be relevant to users:

* [Components](https://github.com/imperial-modaclouds/modaclouds-loadBalancer/wiki/Components)

* [User Guide](https://github.com/imperial-modaclouds/modaclouds-loadBalancer/wiki/User-Guide)

* [Compilation and Running](https://github.com/imperial-modaclouds/modaclouds-loadBalancer/wiki/Compilation-and-Running)

* [Configuration file](https://github.com/imperial-modaclouds/modaclouds-load-balancer-reasoner/wiki/Configuration-file)

[1]: J. Anselmi and G. Casale, “Heavy-traffic revenue maximization in parallel multiclass queues,” Perform. Eval., 70(10), 806-821, 2013.