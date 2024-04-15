Understanding the intricacies of network traffic is essential in the field of cybersecurity and learning about both the physical and abstract aspects of this hierarchy of how networks are made is extremely important. The OSI (Open Systems Interconnection) model is a good reference in troubleshooting and knowing the order of problem diagnosis, with different schools of thought employing different methods as to how problem diagnosis should be carried out, as well as understanding how networks operate from the ground up. Monitoring tools such as Wireshark are very powerful within this context of system networks, allowing the user to analyze all traffic and packets contained in the monitored network.

# Layers of OSI Model

## 1. What does “OSI” stand for?

OSI stands for Open Systems Interconnection and was developed by the International Organization for Standardization (ISO). It is a reference framework that explains the process of transmitting data between computers, divided into seven layers that work together to carry out network functions.

## 2. List the 7 layers of the OSI model and what each one is responsible for.

The 7 layers of the OSI model are as follow:
* Layer 1 - Physical Layer

At the base of the OSI model is the physical layer, which handles the tangible connection between all interconnected devices. This layer operates on bits, or, if we want to speak in a lesser level of abstraction, electric impulses, that make up the information transmitted from one node to another. When receiving data, the physical layer deciphers the received signal into binary before forwarding the 0s and 1s to the Data Link layer, to put a frame together.

* Layer 2 - Data Link Layer (DLL)

The data link layer ensures the transmission of information between nodes in a network. Its primary role is to guarantee error-free data transfer between nodes over the physical layer. The DLL is tasked with delivering packets (referred on this layer as frames) to the appropriate host using MAC addresses. The DLL is divided into two sub-layers known as the Logic Link Control (LLC) and the Media Access Control (MAC).

* Layer 3 - Network Layer

The network layer helps with the transfer of data between hosts in different networks. Additionally, it manages packet routing, determining the most efficient path for transmitting packets among the available paths. It is also where the header with the IP addresses of the sender and the receiver is located in the 7-layer hierarchy. This layer coordinates the seamless communication of data across different network environments. This layer is where devices such as routers operate on.

* Layer 4 - Transport Layer

The transport layer serves as an intermediary between the application and network layers, offering services to the former while receiving services from the latter. Within this layer, data is organized into segments. The transport layer also ensures end-to-end delivery and transmitted data integrity. Crucially, it handles the acknowledgment of successful data transmissions and re-transmits in the event of errors.

* Layer 5 - Session Layer

This layer is tasked with starting connections, maintenance of sessions, handling authentication, and ensuring overall security, such as a connection termination or expiring sessions.

* Layer 6 - Presentation Layer

The presentation layer, often referred to as the Translation layer, is where data from the application layer is extracted and formatted as necessary for transmission over the network.

* Layer 7 - Application Layer

At the highest tier of the OSI model's layer hierarchy is the Application layer, made of and by network applications. These applications generate the data intended for transmission across the network. Furthermore, this layer acts as an interface, allowing services to communicate with the network and presenting data in a digestible form to the end user.

## 3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?

The Physical Layer, the Data Link Layer and the Network Layer are considered "hardware layers", while the Transport Layer all the way to the Application Layer are "software layers". "Hardware layers" primarily deal with the physical components and elements in the transmission of data with their own separate physical devices, while "software layers" imply logical processes responsible for managing data communication and providing network services. For example, everything that happens on your computer's operating system with the Transport Layer onward is all "software".

## 4. How can the OSI model be used in troubleshooting?

The OSI model provides us with a systematic approach to troubleshooting network issues. We can diagnose a problem starting with the physical layer and working our way up the stack, until we pinpoint the problem and fix it. There are schools of thought that believe that working from the top-down is also a valid, if not more effective form of troubleshooting using the OSI model, as many problems are ultimately contained within the "software layers", and digging into the hardware layers to begin with may not be the most optimal approach.

# What is Wireshark and how is it used?

## 1. What is Wireshark?

Wireshark is a industry standard network protocol analyzer and packet sniffing tool. It allows users to capture and browse network traffic on a computer network. Originally named Ethereal, Wireshark is open-source software and is available for various operating systems including Windows, macOS, and Linux.

## 2. What is a packet?

A packet is a unit of data transmitted over a network. It contains information such as source and destination addresses, error detection codes, sequencing information, headers and the payload - the rest of the content contained in that packet.

## 3. What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?

Wireshark accomplishes many things, but three that stand out are:
* Packet Capture

Wireshark captures network packets and provides detailed analysis of their contents. This includes dissecting packet headers, protocols, and displaying packet payloads. This feature allows users to inspect network traffic and identify issues such as network congestion, protocol errors, or security threats.

* Filtering

Wireshark can filter all captured traffic, allowing users to refine the data displayed to their specific needs. Through extensive filtering types and syntax, users can precisely extract relevant information for a more focused analysis of network traffic.

* Visualization

Wireshark lets you visualize the payload and all other aspects of a packet, including headers and any other information contained in them in a format that is easily understood by the end user.

Some nefarious purposes include:
* Packet sniffing for data theft.
* Network topology reconnaissance.
* Exploiting protocol weaknesses to acquire access to otherwise private and restricted servers and services.

Some benevolent purposes include:
* Network performance optimization.
* Troubleshooting network issues.
* Security monitoring and incident response.

## Things I want to know more about

* How to further analyze packets in Wireshark? What can we do with that information?
* How, exactly, can this knowledge empower me as a cybersecurity student, and future professional? Will I be able to sniff out malicious actors with tools like Wireshark?