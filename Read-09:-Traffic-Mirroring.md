Port mirroring is crucial for monitoring inbound and outbound traffic of a network and analyzing what's going on, allowing a "sniffer", or analyzer machine to collect and analyze all the packets. This can be useful for network management and surveillance as a form of threat modelling in cybersecurity, but understanding how SPAN works is also important from the perspective of a potential attacker, to better understand how it works and what they can do with such unfettered access to a network's traffic.

# Traffic Mirroring

## 1. What are the differences between SPAN and TAP?

SPAN, or port mirroring, is the most commonly used solution for capturing traffic, by forwarding a copy of each incoming and outgoing packet from one or several ports of a switch to another bridged port where the analysis device is connected. A network TAP (terminal access point) is more involved method that requires a device that passively captures traffic in a network between two points. For example, a TAP is placed between a router and the endpoint machine: instead of allowing the router to connect to the endpoint directly with a physical cable, two cables are used instead, from the router to the traffic capturing device, and from that same device to the endpoint machine. TAP devices pass all traffic from point A to B, so the devices are still connected to each other, but the TAP is in the middle capturing and analyzing all traffic.

## 2. What types of network devices can support network traffic mirroring?

Routers, switches and firewalls can support network traffic mirroring.

## 3. How can network traffic mirroring be used for network security?

Traffic mirroring, in the context of network security, can be used for:
* Intrusion detection and prevention through IDS
* Malware detection
* Forensic analysis
* Threat intelligence
* Behavioral analysis
Among others...

## 4. Are there any legal or ethical considerations when using network traffic mirroring?

Yes. Traffic mirroring requires a lot of legal and ethical considerations, such as privacy laws and consent from all parties.

## Things I want to know more about

I am interested in learning about network TAP, and other methods of analyzing traffic in a network.