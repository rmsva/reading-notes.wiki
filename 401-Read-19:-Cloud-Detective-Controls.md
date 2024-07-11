## 1. IoCs that GuardDuty can detect

Amazon GuardDuty is a powerful tool that acts as a vigilant watchdog, capable of detecting various Indicators of Compromise (IoCs) within your AWS environment. Here are some of the critical threat indicators that GuardDuty can identify: 

- **Unauthorized Access Attempts:** GuardDuty keeps a close eye on access patterns and immediately flags any unauthorized attempts to access your AWS resources. This includes detecting brute-force attacks, unauthorized API calls, or suspicious login activities. 

- **Compromised EC2 Instances:** By analyzing behavior and network traffic, GuardDuty can identify compromised EC2 instances that may be under the control of an attacker or exhibiting malicious behavior, such as unauthorized software installations or data exfiltration. 

- **Suspicious API Activity:** With its deep integration with AWS CloudTrail, GuardDuty can analyze API calls for suspicious patterns. This includes detecting unusual API usage, privileged actions, or API calls from unexpected locations, potentially indicating malicious activity. 

- **Unusual Network Traffic Patterns:** GuardDuty analyzes network flow logs to identify abnormal traffic patterns. This includes detecting communication with known malicious IP addresses, data exfiltration attempts, or unusual spikes in network activity, which could signify a security breach. 

- **Malicious IP Addresses:** Leveraging threat intelligence feeds, GuardDuty identifies communication with known malicious IP addresses associated with botnets, command-and-control servers, or other cybercriminal activities, helping to prevent potential attacks. 

- **Domain Name Reputation Threats:** GuardDuty assesses domain name reputation and flags any communication with domains known for hosting malware, phishing scams, or other malicious activities, protecting your environment from reputational risks. 

## 2. Data sources for GuardDuty

The power of GuardDuty lies in its ability to aggregate and analyze data from multiple sources within your AWS environment: 

- **VPC Flow Logs:** By analyzing VPC Flow Logs, GuardDuty gains insights into network traffic patterns, helping to identify unusual behavior, unauthorized communications, or potential data exfiltration attempts. 

- **AWS CloudTrail Event Logs:** CloudTrail provides a detailed record of API calls made in your AWS environment. GuardDuty leverages this data to detect suspicious API activity, privileged actions, and potential misuse of AWS services. 

- **DNS Query Logs:** Analyzing DNS query logs helps GuardDuty identify malicious domains and IP addresses, blocking potential threats and preventing unwanted connections. 

## 3. GuardDuty uses access behavior to spot potential malicious activity

GuardDuty employs advanced analytics to spot potential malicious activity by scrutinizing access behavior: 

- It establishes a baseline of normal access patterns for users and resources, accounting for factors such as time of day, location, and frequency of access. 
- By continuously monitoring and comparing current access activities against this baseline, GuardDuty can identify anomalies, such as unusual login times, access from unfamiliar locations, or excessive data downloads, which may indicate compromised accounts or insider threats. 