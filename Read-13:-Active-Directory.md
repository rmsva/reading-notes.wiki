Active Directory is a proprietary software developed by Microsoft for directory and IAM (Identity and Access Management) of domain networks. It is a widely used service that is the at the heart of most corporate and government networks, and is apparently still one of the most widely used solutions for systems administration.

# Active Directory

## 1. What exactly is “Active Directory” and are the key services it provides?

Active Directory (AD) is a piece of software/service made by Microsoft. It was first introduced in Windows 2000 and is now included as a feature in Windows Servers. 
AD has the following key services:

* Active Directory Domain Services ([AD DS](https://www.techtarget.com/search/query?q=Active+Directory+Domain+Services)) – the core Active Directory service used to manage users and resources.
* Active Directory Lightweight Directory Services ([AD LDS](https://www.techtarget.com/search/query?q=Active+Directory+Lightweight+Directory+Services+)) – a low-overhead version of AD DS for directory-enabled applications.
* Active Directory Certificate Services ([AD CS](https://www.techtarget.com/searchwindowsserver/definition/Active-Directory)) – for issuing and managing digital security certificates.
* Active Directory Federation Services ([AD FS](https://www.techtarget.com/searchmobilecomputing/definition/Active-Directory-Federation-Services-AD-Federation-Services)) – for sharing identity and access management information across organizations and enterprises.
* Active Directory Rights Management Services ([AD RMS](https://www.techtarget.com/searchnetworking/definition/access-control-list-ACL)) – for information rights management (controlling access permissions to documents, workbooks, presentations, etc.)

_Source: https://www.cyberark.com/what-is/active-directory/_

## 2. What are the differences between a domain, forest, and tree in Active Directory?

A domain is a collection is objects that share the same Active Directory database. A domain identified by a DNS name (eg. example.com). It is represented by a single triangle, in this sort of topology.

A tree is a collection of one or more domains with a common DNS root designation. For example, marketing.example.com, finances.example.com, admin.example.com, are all part of the same tree.

A forest is a collection of one of more trees that share a common framework, directory configuration, global catalog, schema, but aren't part of the same namespace/DNS root name. A forest is typically used as a security boundary for an enterprise network.

## 3. How can objects (e.g. users, devices) within a domain be grouped?

Objects in Active Directory can be grouped by:

* Users
* Groups
* Contacts
* Computers/Devices
* Shared Folders
* Printers
* Organizational Units (OUs)

It is also possible to set descriptive attributes for each object within each type.

## 4. Explain the benefits of Active Directory, as you would to a family member.

Active Directory is a software that facilitates the deployment and control of a network. This is usually more secure than work groups and letting each computer and user do as they like, is very scalable and offers extensibility to fit any needs to those that use it while offering redundant features to enable contiguous availability of services and the domain as a whole.
While being able to do all of this to a fine degree, AD still retains some simplicity by virtue of centralizing many features that allow for ease of management, reducing time spent configuring the network and the investment needed for more decentralized, separate hardware and tools to achieve similar results.

## Things I want to know more about

I would like to explore Active Directory some more and see what all it can do, especially in an environment with multiple Domain Controllers.