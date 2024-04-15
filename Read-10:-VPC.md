Amazon Web Services (AWS) is the major player in the market for cloud computing. They have an impressive array of services for all manners of digital and virtualized services. This includes virtual networks and virtual machines. A VPC (Virtual Private Cloud) is the groundwork for an isolated, virtualized network within AWS that we can set up with their services.

# Virtual Private Cloud (VPC)

## 1. How can one host within a VPC any services that need to be public?

For a host within a VPC to be public to the rest of the internet, it may require:
* Public subnet with a public facing IP address enabled.
* An internet gateway (IGW) connected to the host within the public subnet.
* Configured routing tables for this purpose.
* Security group, or in other words, as firewall configured for this effect.

It is also possible for a host in a private subnet to be able to connect to the internet, by:
* Creating an Elastic IP, or in other words, a virtual IP address.
* Configuring a NAT Gateway, to simulate an address translation from the private subnet's IP address to a public IP address from the internet Gateway.

## 2. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?

An example of services that would reside in the publicly-accessible part of the VPC include public web pages, such as online stores, blogs, or any other type of public facing content.

For the privately-accessed part of the VPC, that would include the backend services required for certain functions for the services in question, that are not and should not have an access to the rest of the internet, at least not in the same way as the public subnet services. These include databases, storage solutions containing sensitive information and an office backend.

## 3. What are the trade-offs of using a VPC vs traditional infrastructure?

A VPC is entirely virtualized for the consumer, whereas a traditional infrastructure would (albeit, not necessarily all the time) include ownership and management of the physical aspects of the network systems. With a VPC, and AWS in general, you have much more accessible scalability and ease of set up because the physical infrastructures are already in place, allowing for easy deployment of networks, subnets, virtual machines (EC2) and many other things.