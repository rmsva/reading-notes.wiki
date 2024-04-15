Domains are a way to organize a large network that requires a more structured and automated deployment, authentication, authorization and monitoring. These are often used in government networks, hospitals, schools and universities, and so on. A single computer, or even a small network, are usually their own entity, running on workgroups or simply on their own. With domains, systems administrators have a much easier time managing these networks, particularly using what could well be the "motherlode", or one of several, of a network, and the one who controls it all -- the domain controller.

# Domain Controller

## 1. Explain the role of a Domain Controller?

A domain controller controls a domain. It is a server that enable network administrators with ways to manage a large number of computers and users in the domain. These domain controllers facilitate the deployment of services and features in a network and are responsible for the authentication and authorization of all clients connected to the domain, in other words it oversees the entire domain, stores valuable information such as user account database and group policies that are enforced across all devices connected to the domain.

## 2. What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks?

Being able to login in a domain means the user's account is not tied to a specific machine. For example, if an employee's computer crashes and the operating system is corrupted, it is possible to replace the computer with a spare already configured to be part of the domain, and this employee will be able to log into their account and continue what they were doing, even if it's not the same machine.
Conversely, this kind of setup is not foolproof. The larger and more complex a network infrastructure is, the more likely it is that it will have a wider surface for attacks from malicious actors, using social engineering to gain access to authorized accounts, and possibly try to gain access to the domain controller as well. A domain controller is, thus, almost like a single point of failure. If a network relies on a domain controller, and if an attacker is able to harm the domain controller in some way, the entire network is brought down. For this reason, there is redundancy, and large enough networks use more than one domain controller.

## 3. Describe how group policies are used in domains?

Group policies are configurations, or rules, to be enforced within the domain. For example, a system administration can set the domain controller to force newly created user accounts in the domain to set a different password upon first login. These policies exist for a precise and granular configuration of the domain and all operations that happen in it.

## 4. In what other ways can you think of that domains could be used beyond what was presented in the reading?

Domain controllers can be used on a greater scale, for example, to connect an international company's regional offices to one another, through domain forests, composed of many trees, with triangles (domains) contained within, that together form a very large network structure that connects the entire company together on a global scale.

## Things I want to know more about

I want to know more about how Domain Controllers can be used at all scales. As I understand it, domains can range from simple office and small company networks, all the way to nationwide, governmental bodies, to a worldwide network that is interconnected with pyramids of domains stacked on top of each other, forming these trees and forests mentioned above. I would like to see some of those grand examples, and see exactly how they all work together without issues.