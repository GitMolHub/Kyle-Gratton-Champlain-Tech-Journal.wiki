# Introduction
In this lab, we looked at how to create VLANs on [[Cisco Pakcet Tracer]]

# Creating VLANs Using CLI
Just open the CLI, press ENTER to start, then enter the following lines:

`enable`

`conf t`

`vlan <VLAN Number>`

* While still configuration mode for the VLAN, you can give it a name using:
`name <NAME>`

# Configuring an Interface as Access Port
From the CLI, enter these lines:

`enable`

`conf t`

`interface <INTERFACE>`

`switchport access vlan <VLAN #>`

# Configuring an Interface as Trunk Port
From the CLI, enter the following:

`enable`

`conf t`

`interface <INTERFACE>`

`switchport mode trunk`

`switchport trunk allowed vlan add <VLAN #>`