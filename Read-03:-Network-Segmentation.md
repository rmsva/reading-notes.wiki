CIDR notation and network segmentation are essential to deployment and management of secure network systems of any scale. These are concepts that, for a systems administration and cybersecurity professional, should always remain in one's mind. CIDR notation is an excellent way to calculate, and estimate, how many IPs are available to a host, and the overall network it belongs to, which can then be applied to the deployment and segmenting of a network using the concepts of Network Segmentation.

# CIDR Block Notation

## 1. What is CIDR notation? a CIDR block?

 CIDR (Classless Inter-Domain Routing) notation, is a shortened representation of an IPv4 address and its associated network prefix length. It is widely used in networking to specify IP address ranges and network boundaries, which is what a CIDR block is - a block, or range, of IP addresses.

## 2. How many octets are found in an IPv4 address?

An IPv4 address is composed of four octets, separated by dots. For example: `127.0.0.1`, each number separated by a dot is considered an octet, also known as an 8-bit decimal number.

## 3. Setting binary aside and using the decimal system, what is the range of numbers found in an octet?

An octet's number has a range of 0-255 while using the decimal system. In other words, each number separated by a dot can range between 0 and 255.

## 4. What does the final digit after the “/” represent in an IPv4 address?

The final digit after the `/` represents the prefix length or the number of bits that make up the mask. It specifies the size of a network. 

## 5. How many IP addresses are in the CIDR block 10.0.0.0/24?

There are 256 IP addresses in the CIDR block `10.0.0.0/24`. To understand why, the `/24` indicates that the first 24 bits of the IP address are the network prefix, leaving 8 bits for the host addresses within that network. This means that there are 2^8 host addresses within the network, between `10.0.0.0`–`10.0.0.255`.

# Network Segmentation

## 1. In your own words, describe network segmentation.

Network segmentation is the process of dividing a network into smaller zones that are compartmentalized with isolation, security and organization in mind. These can be accomplished in many different ways, on a case-by-case basis, such as simply segmenting departments in an organization using different subnetworks, with different sets of switches, routers and firewalls tailored for each segment of the overall network. In other words, it is the process of "slicing" a network into smaller networks, or network zones.

## 2. Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?

I don't agree with the statement that "network segmentation isn’t important as long as the network is using a well configured firewall". While firewalls are essential components of network security, these are just a small piece of network security. A firewall does not isolate different devices that are used for different purposes: a public-facing website should not be part of the same network zone as the backend database containing sensitive information, and a firewall, even if well-configured and deployed, will not be enough to secure it sufficiently against certain threats. Another example if corporate/office Wi-Fi access vs guest/public Wi-Fi access. These should always be segmented to protect the office environment from potential threats such as packet cloning and MITM (man-in-the-middle) attacks.

## 3. What is a screened subnet?

A screened subnet, also known as a DMZ (demilitarized zone), is an isolated network segment between internal and external networks. The DMZ contains services that need to be accessible from both internal and external networks, while remaining segmented by two or more network devices (normally routers). This allows for secure handshakes as external connections will only be able to communicate with the first external-facing router (also known as the access router) while the internal router protects the internal subnetwork with a different device (known as a choke router).

## 4. Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?

Cameras, ID card scanners, locked doors and biometrics are examples of a type of network segmentation known as traditional physical security. These devices should be in their own segmented network zone away from everything else, since physical breach is often more dangerous than a digital breach.

## Things I want to know more about

I want to learn more about other types of network segmentation and if such concepts should be considered in a home network environment, or if they are only worth considering in corporate/office/data centers.