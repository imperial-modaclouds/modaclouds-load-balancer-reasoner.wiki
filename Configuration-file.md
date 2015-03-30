An example of the configuration file is like:
```
<?xml version="1.0" encoding="utf-8"?>
<loadBalancer>   
    <path>/data/LBData.mat</path>
    <haproxyIPGold>http://10.0.0.101:5000</haproxyIPGold>
    <frontendNameGold>backend_gold</frontendNameGold>
    <haproxyIPSilver>http://10.0.0.102:5000</haproxyIPSilver>
    <frontendNameSilver>backend_silver</frontendNameSilver>
    <revenue>1,1</revenue>
    <algorithm>Heuristic</algorithm>
    <period>60</period>
</loadBalancer>
```

For each field, it has the following meaning:
* path: the path to file which contains the information about the demands generated from the MODAClouds SDA

* haproxyIPGold: the IP address of the Haproxy load balancer for gold users

* frontendNameGold: the name of the frontend for the Haproxy load balancer for gold users

* haproxyIPSilver: the IP address of the Haproxy load balancer for silver users

* frontendNameSilver: the name of the frontend for the Haproxy load balancer for silver users

* revenue: the revenue for each class of user

* algorithm: the algorithm for the load balancing reasoner to use. Currently it's either "Heuristic", "LI" or "LD". The first two are the load-independent algorithms and the last one is the load dependent algorithm. 

* period: the period of time to change the weights of the Haproxy load balancer
