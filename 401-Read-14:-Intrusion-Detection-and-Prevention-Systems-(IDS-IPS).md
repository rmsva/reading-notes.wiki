## 1. Firewalls vs. IDS

Firewalls and Intrusion Detection Systems (IDS) are both essential components of a comprehensive cybersecurity strategy, yet they serve distinct purposes:

- Barrier vs. Sentinel: Firewalls act as a formidable barrier between an internal network and external sources. They meticulously control incoming and outgoing traffic based on predetermined rules, either allowing or blocking data packets. IDS, on the other hand, serve as vigilant sentinels, continuously monitoring network traffic for any suspicious activities or potential security breaches.

- Active Control vs. Passive Monitoring: Firewalls take an active role in shaping network traffic by enforcing predefined security rules. They actively allow or deny passage to data packets, acting as bouncers at the network's entrance. IDS, in contrast, adopt a more passive stance, quietly observing data packets as they traverse the network and analyzing them for any signs of malicious intent.

## Circumstances to choose a network-based IDS over a host-based IDS

There are several compelling reasons to opt for a network-based Intrusion Detection System (IDS) over a host-based IDS:

- Monitoring Multiple Hosts: Network-based IDS excel at monitoring a large number of hosts simultaneously. This capability is particularly advantageous when you need to oversee a diverse range of systems and devices within your network. 

- Detecting Network-Wide Threats: Network-based IDS can identify and analyze threats that span across multiple hosts. They provide a broader perspective, helping to uncover coordinated attacks or widespread vulnerabilities that impact multiple systems. 

- Limited Host Access: If your organization lacks administrative access to host systems, a network-based IDS becomes the logical choice. It allows you to monitor network traffic and detect potential threats without requiring host-level permissions. 

- Centralized Monitoring: With a network-based IDS, security teams gain a centralized view of network activity. This centralized monitoring simplifies the process of spotting patterns, anomalies, and potential threats, making it easier to respond to incidents efficiently. 

- Resource Limitations: Given limited resources, a network-based IDS can provide comprehensive coverage without the need for agent deployment on individual hosts. This makes it a cost-effective solution, especially for organizations with constrained resources.

## Three major NIDS drawbacks

While Network-based Intrusion Detection Systems (NIDS) offer valuable network-level monitoring, they do have a few limitations to consider:

1. Host-Specific Attacks: NIDS primarily focus on network-level activity, so they may overlook certain attacks targeted at individual hosts. These attacks, designed to exploit vulnerabilities on specific hosts, can sometimes fly under the radar of NIDS. 

2. Limited Visibility into Encrypted Traffic: As NIDS analyze network traffic, they encounter encrypted data. While this encryption safeguards privacy, it also limits the visibility of NIDS, making it challenging to detect threats hidden within encrypted packets. 

3. Scalability and Performance: NIDS face challenges when it comes to scalability. As network size and traffic volume increase, the system may struggle to keep up, leading to potential performance issues and delayed threat detection.