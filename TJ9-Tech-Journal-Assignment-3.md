# Lab 8.1
First I assigned all of the interfaces. and I also assigned IPs to west and east PCs.\

I defined the OSPF as 1 and I added the networks and also the area as well.
On West-router I did the following:\
`(config)router ospf 1`\
`(config-router) network 10.11.1.32 0.0.0.3 area 0`\
`(config-router) network 10.11.40.0 0.0.0.255 area 0`

East-Router Click cli:\
`(config)router ospf 1`\
`(config-router) network 10.11.1.20 0.0.0.3 area 0`\
`(config-router) network 10.11.20.0 0.0.0.255 area 0`

Data center Router Click cli\
`(config)router ospf 1`\
`(config-router) network 10.11.1.0 0.0.0.7 area 0`\
`(config-router) network 10.11.1.20 0.0.0.3 area 0`\
`(config-router) network 10.11.1.32 0.0.0.3 area 0`

Border Router:\
`(config)router ospf 1`\
`(config-router) network 10.11.1.0 0.0.0.7 area 0`

# Lab 9.2 Challenge 2
On the BTV router, I did the following:\
`(config)# ip route 0.0.0.0 0.0.0.0 192.168.2.1`\
`configure terminal`\
`(config)# router ospf 1`\
`(config-router)# default-information originate`\
`(config-router)# exit`\
`(config)# router bgp 3033`\
`(config-router)# redistribute ospf 1`

On the Vermont ISP Router:\
`(config)# router bgp 1010`\
`(config-router) neighbor 192.168.2.2 remote-as 3033`\
`(config-router) neighbor 192.168.1.2 remote-as 2054`\
`(config-router) network 192.168.1.0 mask 255.255.255.252`\
`(config-router) network 192.168.2.0 mask 255.255.255.252`

on Pacific ISP Router:\
`config)# router bgp 2054`\
`(config-router) neighbor 192.168.1.1 remote-as 1010`\
`(config-router) neighbor 192.168.3.2 remote-as 34908`\
`(config-router) neighbor 192.168.4.2 remote-as 5132`\
`(config-router) network 192.168.1.0 mask 255.255.255.252`\
`(config-router) network 192.168.3.0 mask 255.255.255.252`\
`(config-router) network 192.168.4.0 mask 255.255.255.252`

on Partner ISP Router:\
`(config)# router bgp 34908`\
`(config-router) neighbor 192.168.3.1 remote-as 2054`\
`(config-router) network 10.15.6.0 mask 255.255.255.0`\
`(config-router) network 192.168.3.0 mask 255.255.255.252`

on Customer ISP Router:\
`(config)# router bgp 5132`\
`(config-router) neighbor 192.168.4.1 remote-as 2054`\
`(config-router) network 10.200.24.0 mask 255.255.255.0`\
`(config-router) network 192.168.4.0 mask 255.255.255.252`