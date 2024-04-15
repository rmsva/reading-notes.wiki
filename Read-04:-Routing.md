Knowing how to set up your network is important in the field of systems administration. In the field of virtualization, it's important to know how to connect all of the different virtual machines, since they are compartmentalized from the rest of your main host's network. To do this, it's important to understand routing and its many notions, different configurations and modes within said configurations. It is the aspect of networking that allows us to connect many local area networks amongst themselves, which is the foundation of global networks such as the internet itself.

# Routing

## 1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?

There are two main ways of doing this, one is specifically for this function, while the other is a toggle that exists in all other network modes available in VirtualBox. The network mode specific to simulate an unplugged network cable is called **Not Attached**, but all network modes have a checkbox called **Cable Connected**, and unticking it will yield the same result.

## 2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?

**Bridged Adapter** is the network mode that allows the VirtualBox user to run a VM (in this case, a virtualized server) that would be fully accessible from a physical local area network. This mode utilizes the host's own network interface for a direct network connection with the physical hosts of a network. In other words, it acts as a "bridge" between the virtualized environment and the physical hosts and network.

## 3. What are the three options of promiscuous mode and what does each do?

The three modes of using promiscuous mode are:
* Deny - Any data that is not intended for the virtual environment, in this case a VM set up with this type of promiscuous network mode, is hidden from it. This is the default option.
* Allow VMs - All traffic is hidden from the virtualized network adapter except traffic to and from other VMs.
* Allow All - Unrestricted mode whereupon a VM can see all incoming and outgoing traffic.

## 4. What is Port Forwarding?

Port forwarding consists of capturing traffic directed to a specific IP address and port, as well as rerouting it to a different IP address and/or port. Special applications can be used on computers and other router devices to configure this network mechanism. A common scenario for port forwarding is enabling external access to specific network services obscured by NAT. Once port forwarding rules are established, clients can access these services from external connections by connecting to the router's external IP address and designated port.

## Things I want to know more about

I would like to know more about the difference between these network types and how they can apply to non-virtualized environments, too, if at all.