# Introduction
In this lab, we used router commands to manually advertise subnets between routers.

# Configuring Static Routes
According to [this handy .pdf i found](https://www.cisco.com/c/en/us/td/docs/routers/nfvis/switch_command/b-nfvis-switch-command-reference/ip_route_commands.pdf), you can use the "ip" command to configure static routes. The prefix is:
* `ip route <prefix> <mask> <ip-address> [metric-value]`
    * <prefix> is the IP for the destination.
    * <mask> is the subnet mask in dotted decimal format.
    * <ip-address> is the IP address of the next hop to reach <prefix>
    * [metric-value] is the metric of the route. The valid range is from 1-255, with the default value being 6 when left blank.
# Static Routing on Edge Routers
These commands work when routing on edge routers to route between different networks. Just made sure the <ip-address> is for the next hop, even if the next hop goes to a router that'll pass it on to another router.