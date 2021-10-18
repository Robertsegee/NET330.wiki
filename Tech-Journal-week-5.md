Setting up Static NAT interfaces -  
(Router 1 which connects to the server)   
Router>enable  
Router#configure terminal  
Router(config)#hostname R1  
R1(config)#interface fastethernet 0/0  
R1(config-if)#ip address 10.0.0.1 255.0.0.0  
R1(config-if)#no shutdown  
R1(config-if)#exit  
R1(config)#interface serial 0/0/0  
R1(config-if)#ip address 20.0.0.2 255.0.0.0  
R1(config-if)#no shutdown  
R1(config-if)#exit  
  
(Router 2 which is connecting the hosts)
Router>enable
Router#configure terminal  
Router(config)#hostname R0  
R0(config)#interface fastethernet 0/0  
R0(config-if)#ip address 30.0.0.1 255.0.0.0  
R0(config-if)#no shutdown  
R0(config-if)#exit  
R0(config)#interface serial 0/0/0  
R0(config-if)#ip address 20.0.0.1 255.0.0.0  
R0(config-if)#clock rate 64000  
R0(config-if)#bandwidth 64  
R0(config-if)#no shutdown  
R0(config-if)#exit  

Then set up routing  R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1    R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2    
Then create inside and outside on NAT interfaces  
R1(config)#interface fastEthernet 0/0  
R1(config-if)#ip nat inside  
R1(config-if)#exit  
R1(config)#interface serial 0/0/0  
R1(config-if)#ip nat outside  
R1(config-if)#exit  

***

NAT PAT CONFIG  
 
R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0  (create pool)  
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255 (create listing)  
R1(config)#ip nat inside source list 1 pool test overload  
IF it works then you can do show ip nat translations and get the following results  
R1#show ip nat translations  
Pro  Inside global     Inside local       Outside local      Outside global  
icmp 30.0.0.120:1        192.168.0.7:1      20.0.0.2:1         20.0.0.2:1  
icmp 30.0.0.120:2        192.168.0.7:2      20.0.0.2:2         20.0.0.2:2  
icmp 30.0.0.120:3        192.168.0.7:3      20.0.0.2:3         20.0.0.2:3  
icmp 30.0.0.120:4        192.168.0.7:4      20.0.0.2:4         20.0.0.2:4  
