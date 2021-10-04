## Nat Configuration
* First you will want to configure your IP address on the router, once this is done, you can move onto setting up NAT
### Configuring routing
* For this step, you will want to use the command **_ip route_** in the configuration section
## Configuring Static NAT
* In this step, you will need to take the interfaces that you configured in the first step, the selection of **_ip nat inside_** or **_ip nat outside_** will depend on what interface was configured with the internal address vs the external address
* After that is configured, you will need to make a static route using the command **_ip nat inside source static "Internal address" "External Address"_**
