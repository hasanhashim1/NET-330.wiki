# Lab 5.1
First, we did is setting up the static NAT and it was easy is not that hard. We had a web server connected to it by using a private IP address. Our task was to make the webserver shows up in public using the public IP address. In order to do that we need to make a configuration on NAT. There are useful commands for that:\
|Router 1|Router 2|
|---|---|
`enable`| `enable`
`config t`| `config t`
`hostname R1` | `hostname R2`
`interface fastethernet 0/0` | `interface fastethernet 0/0`
`ip address 10.10.10.10 255.0.0.0` | `ip address 30.30.30.30 255.0.0.0`
`no shut` | `no shut`
`exit` | `exit`
`interface serial 0/0/0` | `interface serial 0/0/0`
`ip address 20.20.20.20 255.0.0.0` | `ip address 20.20.20.30 255.0.0.0`
`no shut` | `bandwidth 64`
`exit` |` no shut`
|  | `exit`|

* We not done yet we need to allow the two routers to talk to each other, to do that I used the following commands:\
interface fastEthernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
ip nat inside source static 10.10.10.1 50.50.50.50\


| commands |
| :---: |
| `interface fastEthernet 0/0` |
| `ip nat inside` |
| `exit `|
| `interface serial 0/0/0` |
| `ip nat outside` |
| `exit `|
| `ip nat inside source static 10.10.10.1 50.50.50.50` |
Now we all done!

# Lab 5.2
First we need to configer our outside and inside network, in my case the fa0/0 is the inside and the s0/0 is my outside. the commands that I used are:\

`interface fastEthernet 0/0`\
`ip nat inside`\
`exit`\
`interface serial 0/0/0`\
`ip nat outside`\
`exit`

Now it's time to configuer my NAT pool, in my case I have one ip so.
The commands That I used are:
`ip nat pool TestPool 30.0.0.120 30.0.0.120 netmask 255.0.0.0`\
`access-list 1 permit 192.168.0.0 0.0.0.255`\
`ip nat inside source list 1 pool test overload`\
In this point my NAT be running and it is running.















