# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
* For this project, I assumed the role of tech specialist at a fictitious company, Northstar Medical Group, who's current Identity Lifecycle workflow was not managed up to standards.  Users were added manually to system and there was no Active Directory, permission and access controls were misplaced or absent, and there were no recorded audit trails or documentation.  

## Solution Overview
* The problem was remedied by creating a new domain for the company and installing and configuring Active Directory Users and Computers.  Four OU's were created, each to represent a department within the company and their policies, while also creating their respective security group to allow access and handle permissions for users, all providing Role Based Access Control to Northstar Medical Group.  A mock ticket was also simulated where a user was configured with the incorrect level of access, where the issue was investigated, resolved, and documented.

## Tools Used
* Windows Server
* Active Directory Domain Services
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Simulated and solved mock ticket where user was given incorrect access to resources 
* Fully documented steps from start to finish 
