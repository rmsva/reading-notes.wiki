## 1. You just got a new job as a Cyber Threat Analyst, how would you explain your role to a family member?

My role as a Cyber Threat Analyst involves protecting organizations from potential online threats and cyberattacks. It's like being a detective, investigating and analyzing patterns to uncover potential dangers before they cause harm. 

Every day, I am diving into the complex world of cybersecurity, studying the tactics and techniques used by cybercriminals to exploit vulnerabilities. By understanding their methods, I can help organizations strengthen their defenses and safeguard their valuable data, systems, and networks. 

## 2. PowerShell as an effective attack vector

One of the tools that is often exploited is PowerShell, and here's why it's an effective weapon in the arsenal of attackers:

- **Pre-installed on Windows:** PowerShell comes built into most Windows systems, which means attackers don't need to install anything extra. This widespread availability gives them immediate access to a powerful tool on many target machines.

- **Powerful Scripting Capabilities:** PowerShell is incredibly versatile, offering attackers a wide range of options. With its scripting capabilities, they can execute malicious commands, manipulate files, and even manage system processes to carry out their malicious activities.

- **Memory Execution:** One of the most concerning aspects of PowerShell is its ability to execute scripts directly from memory. This means the malicious code doesn't need to touch the hard disk, making it much harder for traditional antivirus software to detect and intercept.

## 3. Two mitigations against PowerShell attacks

To defend against malicious use of PowerShell, there are a few key strategies we can employ: 

- **Detailed Script Block Logging:** By turning on this feature, we can monitor and record all PowerShell activities. This provides visibility into what scripts are running and helps detect any suspicious or unauthorized use.

- **Constrained Language Mode:** Implementing this mode restricts the capabilities of PowerShell scripts, limiting what they can do. This reduction in script flexibility significantly lowers the potential for abuse by attackers, as they rely on PowerShell's full capabilities to execute complex attacks.