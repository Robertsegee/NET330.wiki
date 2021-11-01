Steps for setting up OSPF:   
* First make sure all connections and ips are assigned to the appropriate interfaces   
* router OSPF (instance number)
* config-router: network (net address) (wildcard mask) area 0   
Repeat these steps on each of the routers on the network and it should then work.   

***

Steps for setting up BGP:
* If connecting to an OSPF do the following commands
* ip route 0.0.0.0 0.0.0.0 (ip of what OSPF router is connecting to)
* default-information originate
* redistribute ospf (instance number) 

***

* Set up connections and IPS on all external routers
* router bgp (AS number for router)
* config-router: neighbor (ip of peer) remote-as (as number of pear) 
* network (ip of connection) mask (mask) 
Repeat these steps on all routers externally from the OSPF and BGP should then work