Network Address Translation (NAT) is a key component of inter-network communications. Without it, connecting multiple devices from a local area network to other networks using a public IP address much more challenging. NAT exists to allow multiple local devices to access the Internet through a single public/external address, through translation, as the name implies. This is a core component in networking and connecting to the Internet, and understanding how this part of the networking apparatus operates is very important for networking and cyber security.

# Network Address Translation (NAT)

## 1. What is the main purpose for implementing NAT on a network?

 The main purpose of implementing NAT on a network is to translate local IP addresses and ports into a single or multiple public IP addresses and ports in a way that would not directly expose or compromise the local area network and the hosts contained within it. An outbound packet is sent from local are networks hosts with their private IP address, and then translated with NAT to be sent out of the border router with the public IP address of that router. It is the same process with incoming traffic, but reversed- when a packet enters the local network, the public/external IP address is converted to the private IP address and is sent to the correct destination host.

## 2. At what layer of the OSI model does NAT happen?

Since NAT deals with the translation of IP addresses, which are located at Layer 3 (Network Layer), then this process also happens at that same layer.

## 3. What happens to packets when NAT runs out of addresses in the pool of available IPs?

If the Network Address Translation mapping runs out of available IP addresses in the configured pool, then the packets are dropped and an ICMP packet will be sent, signaling that the host is unreachable to the destination.

## 4. What disadvantage does using NAT pose for routers?

Some of the disadvantages pose for routers are:
* The process of translation causes delays from switching pathways.
* Not all applications are compatible or functional with NAT. Some may work but not too well.
* Makes tunneling protocols much harder to configure and run.
* Forces the router, a Layer 3 device, to operate on Layer 4 (Transport Layer) as well, since NAT deals with port numbers as well, when ports otherwise should not be tampered with on that level.

## Things I want to know more about

I want to figure out best practices for NAT usage in networks. For example, with a virtualized NAT Network environment, connected to host-only subnets, should I use NAT on the subnets, or in the firewall/routers contained within those host-only subnets?