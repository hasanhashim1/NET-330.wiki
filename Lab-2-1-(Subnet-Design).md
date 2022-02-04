# Cisco Switches/Routers
* There are a lot of commands that we could use to navigate to different modes on Cisco Switches/Routers, and also there are commands to show what mode you are in.

| Commands            | Description                      |
| -------------       | -------------                    |
| configure terminal  | Entering the configuration mode  |
| interface           | The Interface Configuration      |
| configure           | Global Configuration             |
| interface VLAN (vlan# here) | VLAN Interface Configuration   |
| show interface      | It shows the interfaces configuration               |
| enable              | EXEC mode                        |
| show interface switchport | that's will show you the ports|

# VLANS
Now I will show you how to create VLANs on a switch

* First thing first is to create VLAN name and number to do that I used the following commands: 
1. vlan (vlan #) 
1. name (vlan name)

* Now we need to turn on the IP routing and for that I used the following command:
1. IP routing 
1. interface vlan (vlan#)
1. ip address (ip address here) (subnet mask )

# Poerta and access 
To configure a port we need to use the following commands:
1. configure terminal
1. interface (interface name)
1. switchport trunk allow vlan (vlan# range)

* To configure access ports I used the following commands:
1. configure terminal 
1. interface (interface name)
1. switchport access vlan (vlan#)


# Configure interfaces in "ranges"

* To Configure VLAN Ports using Switch I used the following commands: 
1. interface range FastEthernet 0/x-y (Ex: (config) interface range FastEthernet 0/5-12)




