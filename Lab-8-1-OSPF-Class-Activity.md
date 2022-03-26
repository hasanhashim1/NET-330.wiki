Setting up OSPF in packet tracer.\
Use IP info above to configure the network (this means assigning IP addresses to the appropriate router interfaces)

# Interfaces configuration:
East-Router:\
`interface GigabitEthernet 0/0`\
`ip address 10.6.1.21 255.255.255.252`\
`exit `

`interface GigabitEthernet 0/1`\
`ip address 10.6.20.1 255.255.255.252`\
`exit `

Data center:\
`interface GigabitEthernet 0/0`\
`ip address 10.6.1.22 255.255.255.252`\
`exit `\
`interface GigabitEthernet 0/1`\
`ip address 10.6.1.33 255.255.255.252`\
`exit`\
`interface GigabitEthernet 0/2`\
`ip address 10.6.1.2 255.255.255.248`

West router:\
`interface GigabitEthernet 0/0`\
`ip address 10.6.1.34 255.255.255.252`\
`exit `\
`interface GigabitEthernet 0/1`\
`ip address 10.6.40.1 255.255.255.0`\
`exit`

Border Router:\
`interface GigabitEthernet 0/0`\
`ip address 10.6.1.1 255.255.255.248`\
`exit `

# OSPF Configuration:
East-Router:\
`router ospf 1`\
`network 10.6.20.0 0.0.0.255 area 0`\
`network 10.6.1.20 0.0.0.3 area 0`

Data center:\
`router ospf 1 `\
`network 10.6.1.20 0.0.0.3 area 0`\
`network 10.6.1.32 0.0.0.3 area 0`\
`network 10.6.1.0 0.0.3.255 area 0`

Border-Router:\
`router ospf 1`\
`network 10.6.1.0 0.0.3.255 area 0`

West Router:\
`router ospf 1`\
`network 10.6.1.32 0.0.3.255 area 0`\
`network 10.6.40.0 0.0.0.255 area 0`







