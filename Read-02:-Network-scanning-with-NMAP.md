Network and port scanning tools such as Nmap matter in the field of networking and systems administration, and cybersecurity, for their ability to assess vulnerabilities and weaknesses by identifying open ports in a network, network topology, detect all connected devices, operating systems, including their versions and specific information such as service and protocol versions to ensure that they are not out-of-date and prone to vulnerabilities to be exploited by malicious actors. By providing these insights of the scanned network, these can be used for network optimization and creating more robust security measures. In short, these tools are major contributors for improving networks against cyberattacks and maintaining the integrity of any network infrastructure, but they can also be used by these same malicious actors to probe and exploit vulnerable networks with the same methods.

# What is a port scanner and how does it work?

## 1. What is a port? Describe it with an analogy that would help a family member understand.

Using the metaphor given during the lecture, in the context of networks, a port is like a docking area in a harbor. A ship captain cannot dock at just about any port, or "docking area". The port needs to be open, and requires that no other ships are docked in the same space. In other words, the SSH ship can dock at port 22 (used primarily for SSH and SFTP) if the port is unused by other ships, and if the port itself is open. If port 22 is being used by the SSH ship, other ships that would like to use that port cannot dock. If port 22 is closed, then not even the SSH ship can dock there.

## 2. What does a port scanner send to a port to check the current status?

A port scanner sends a request to a port that can use a variety of methods depending on the desired outcome and how stealthy you want to be. For example, a simple ping scan test using ICMP protocol is a good preliminary task, or in case of TCP, a half-open handshake (client sends a SYN request and just notes the SYN-ACK response, not sending an ACK response back, thus never completing the 3-way handshake), a complete handshake, a payload with UDP protocol (for example, a DNS request to UDP port 53). There are more advanced and stealthier scanning methods, such as sending a FIN flag through TCP and reading the result from the target (nothing means it's open, RST means it's closed), X-MAS scan, NULL packets, among other techniques.

## 3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.

When a port scanner sends a request to connect, it will receive one of three responses:
* Open or Accepted: The target system acknowledges the connection and responds back.
* Closed or Not Listening: The system responds that the port is currently in use and/or unavailable.
* Filtered, Dropped or Blocked: No response whatsoever.

## 4. What is the difference between TCP and UDP?

Transmission Control Protocol (TCP) is a connection-oriented protocol that ensures reliable and ordered delivery of data, error checking, retransmissions, and flow control. UDP (User Datagram Protocol) is connectionless, meaning it sends data without establishing a connection. UDP offers minimal overhead and is suitable for applications where speed and efficiency are more important than reliability, such as real-time video streaming or online gaming. Applications that use UDP protocol just send the data without any reliability or sequencing features in place, so packets have less overhead and are not guaranteed to be transmitted in the correct order and can be dropped. If a packet is dropped and lost, it is lost forever. TCP is used for tasks that require reliability and ordered delivery of data, such as file transfers, web browsing, email and remote logins (SSH).

# Common Ports

## 1. List and describe the ports used:

* Telnet (TCP port 23) is a protocol that allows users to remotely access and manage devices or systems over a network. It provides a CLI (command-line interface) to interact with remote devices. Telnet is often used for tasks like remote administration, troubleshooting, and testing network services. This protocols sends everything in plain text so it is insecure and more secure alternatives such as SSH are recommended over it.

* SSH (TCP port 22) is the Secure Shell protocol, used for secure remote logins, file transfer, and command execution. It provides encrypted communication between a client and a server, commonly used by system administrators for remote connections and managing of servers.

* DNS (UDP port 53) is the Domain Name System protocol and is used for resolving domain names to IP addresses and vice versa. DNS is essential for translating IP addresses into easier to read and memorize domain names (example: github.com).

* SMTP (TCP port 25) is the Simple Mail Transfer Protocol, used for communicating between email clients and servers. It's the standard protocol for email on the internet.

* HTTP (TCP port 80) is the default port for Hypertext Transfer Protocol, used for transmitting webpages and other content. When you access a webpage in your browser, it typically communicates with the server over port 80.

* HTTPS (TCP port 443) stands for Secure HTTP, and it encrypts the data transmitted between the web server and the client, providing a secure way to browse the internet, log in to websites and sensitive services such as online banking.

* RDP (TCP port 3389) is Remote Desktop Protocol, used for remote desktop connections. It allows users to remotely control a system over a network, commonly used for remote administration and support with a graphical user interface, as opposed to a command-line interface like with SSH.

* Ping is part of the Internet Control Message Protocol (ICMP) and does not use ports because it is part of the IP family protocol, in the Transport Layer of a network.

## Things I want to know more about
I want to figure out how to best memorize all of these ports and more, as I understand they are very important to keep in mind moving forward.
I want to learn how to best use all of these different protocols and explore other interesting ones.