### Creating a Subnet
* Remember to start with the largest section and work your way down from there.
### Setting an IP address for the Vlan
* (config)interface vlan 100 (brings you into vlan interface config mode)
* (config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
* NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan