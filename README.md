# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
* For this project, I assumed the role of tech specialist at a fictitious company, Northstar Medical Group, whose current Identity Lifecycle workflow was not managed up to standards.  Users were added manually to system and there was no Active Directory, permission and access controls were misplaced or absent, and there were no recorded audit trails or documentation.  

## Solution Overview
* The problem was remedied by creating a new domain for the company and installing and configuring Active Directory Users and Computers.  Four OU's were created, each to represent a department within the company and their policies, while also creating their respective security group to allow access and handle permissions for users, all providing Role Based Access Control to Northstar Medical Group.  A mock ticket was also simulated where a user was configured with the incorrect level of access, where the issue was investigated, resolved, and documented.

## Project Walkthrough

### 1. Domain created
The new NMG.com domain in Active Directory Users and Computers.

![NMG.com domain in Active Directory Users and Computers](Screenshots/D1_Domain_Creation.png)

### 2. Organizational units added
One OU for each department: Finance, HR, IT, and Operations.

![Finance, HR, IT, and Operations OUs under NMG.com](Screenshots/D2_OUs_Created.png)

### 3. Users and security groups added
All 15 users and the four security groups in their department OUs. This was taken before the mock ticket, so Jane Cooper is still in Operations.

![Expanded Active Directory tree showing all users and security groups](Screenshots/D3_Expanded_AD_Tree.png)

### 4. Mock ticket NMG-0047: the problem
Jane Cooper couldn't access HR resources. Her account was in the Operations OU and the Operations-Users group instead of HR.

![Jane Cooper in the Operations OU and Operations-Users group](Screenshots/D4_jcooper_WrongOU_group.png)

### 5. Mock ticket NMG-0047: the fix
First, I moved her account to the HR OU.

![Jane Cooper in the HR OU](Screenshots/D4_jcooper_correctOU.png)

Then I replaced her Operations-Users membership with HR-Users.

![Jane Cooper as a member of HR-Users](Screenshots/D4_jcooper_correctGroupMembership.png)

See the [full incident report](Incident-Reports/NMG-0047-Resolution.txt) for details.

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
