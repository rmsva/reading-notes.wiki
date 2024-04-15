AAA is a standard-based framework used to control who is permitted to use network resources (through authentication), what they are authorized to do (through authorization), and capture the actions performed while accessing the network (through accounting). Understanding this framework is very important in cybersecurity for a more thorough perspective on how certain types of networks that require authentication, authorization, and then accounting to maximize security and control.

# Computer Networking - AAA (Authentication, Authorization and Accounting)

## 1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

The first A from AAA stands for Authentication. Authentication is the process that validates the identity of the user or entity that is connecting to the network. This would be akin to your ID card that contains your name, birth date, and other important information that tells others who you are. Without your ID card to verify, for example, your age, you would not be able to enter a night club. In the same manner, you require authentication to be able to utilize a network with an AAA framework in place.
The second A stands for Authorization. This process consists of policies that grant or revoke certain abilities and accesses for each user. For example, a network administrator is authorized to do more with, and have access to, more of the network than a guest or regular user. This process is meant to determine what resources and privileges an authenticated user has (or, in case of no authorization, a lack thereof). For example, going back to the night club analogy, your ID tells security who you are, and what you have access to. You could be a regular club goer, an employee, or a VIP. All of those have different privileges and access to different resources in such an environment.
The last A stands for Accounting. This third and last process is all about logging and accountability. It's all about record-keeping and tracking of user activities on a computer network, as well as holding them accountable should they misuse or violate any policies of the network they are connected to. This process is meant to guarantee non-repudiation: to always have as much data about one's activity as possible so that they cannot deny that they did something, such as in case of a malicious actor violating rules and policies of a network. This is akin to security personnel and cameras taping the club goers. If a customer is belligerent and causes problems, the club has proof of their wrongdoing, and they cannot refute or deny that they did it, thus ensuring that they are held accountable for their actions.

## 2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?

In case the ACS server fails to authenticate a user during AAA, the administrator should use the database of the device as backup. If the user cannot be authenticated with that backup solution, then the user will not be able to be authenticated, and won't be able to use the network as intended.

## 3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

A NAS (Network Access Server) plays the role of sending authentication requests to the ACS server (which can use different protocols, such as RADIUS or TACACS+) and the latter makes a decision if the user can access network resources or not based on the credentials provided. This NAS acts as a barrier between the user to log in to the network and the network contained within, and the ACS server is part of that same network, and is the first point of contact with the network after the NAS.

![](https://www.pynetlabs.com/wp-content/uploads/2022/11/AAA-.jpg)

_Source: https://www.pynetlabs.com/what-is-aaa-in-networking/_

# RADIUS Concepts

## 1. What are the benefits of using RADIUS for authentication and authorization?

RADIUS streamlines and centralizes the AAA framework. It enables a company to maintain user profiles in a central database that all remote servers can share. Having a central database provides better security, enabling a company to set up a policy that can be applied at a single administered network point. A central database also makes it easier to track usage for billing for the network access or internet service provider and for keeping network statistics.

## 2. What is RADIUS and what does it stand for?

RADIUS stands for Remote Authentication Dial-In User Service and is a client-server protocol (plus software) that enables remote access servers to communicate with a central server to authenticate users and authorize access.

## 3. Research: What encryption algorithms does RADIUS use?

RADIUS uses PAP, CHAP, MS-CHAP and EAP as methods of authentication. These are encrypted in transit, though the transmission of passwords are done differently depending on the method. The PAP method sends the passwords in clear-text, allowing them to be encrypted in different ways in transit, which also includes SSL/TLS during transmission. CHAP uses a calculated MD5 hash between a random challenge and the server-side stored password fetched in clear-text. If the hashes are identical then the authentication is successful. This can also be used with other forms of encryption during transit. MS-CHAP is similar to CHAP, but it uses MD4 and DES instead of MD5 for hashing. EAP itself is a protocol that carries other authentication protocols. All of these forms of authentication and encryption can and should be supplemented by extra layer of security, such as Two-Factor Authentication and One-Time Passwords.

## Things I want to know more about

I would like to look into RADIUS more in-depth and understand how all of these different protocols and processes operate on top of each other to make this form of AAA secure.