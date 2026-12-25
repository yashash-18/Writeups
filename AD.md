# AD (Active Directory)
**- Active Directory is a live directory or a database that stores the user accounts, passwords, file shares, security groups and their respective permissions** <br>
**- A group could be made of users, computers and file shares** <br>
**- The reason why we use groups within AD is frequently for security purposes..We can use AD and group policy toegther to assign specific permission for objects within Active** <br>
**- The purpose of AD is to handle security authentication across the domain** <br>
**- AD allows only authorized users to log on to the network** <br>
## Active Directory is comprised of three primary layers: domains, trees, and forests.
### Domains: A domain encompasses a collection of objects, such as users or devices, sharing a common database.
### Trees: Trees are groups of these domains linked by a shared structure.
### Forests: A forest represents the collection of multiple trees, interconnected through trust relationships, forming the uppermost layer of the organizational structure.
### Domain Services: Centralizes data storage and manages interactions between users and domains, including authentication and search functionalities
## Kerberoast
**- Kerberoasting focuses on the acquisition of TGS tickets, specifically those related to services operating under user accounts in Active Directory (AD), excluding computer accounts. The encryption of these tickets utilizes keys that originate from user passwords, allowing for offline credential cracking. The use of a user account as a service is indicated by a non-empty ServicePrincipalName (SPN) property.<br>
Any authenticated domain user can request TGS tickets, so no special privileges are needed.** <br>
## Role of SPN
**- When a user tries to access a service, the client presents the SPN to the Domain Controller. Active Directory finds the account linked to that SPN and issues an encrypted Kerberos ticket so the user can securely connect without sending passwords over the network** <br>
**- Every SPN must be unique across an Active Directory forest. If an SPN is missing or duplicated across two accounts, Kerberos fails and the system may fall back to older, less secure protocols like NTLM** <br>
## In an Active Directory network, three main players make this happen: 
### - the Client (your computer/browser), 
### - the KDC (Key Distribution Center, which lives on your Domain Controller and acts as the central security guard)
### - the Service (the file server, database, or website you want to use).
## How does it work
**>> You log in: You type your username and password into your work computer.** <br>
**>> Client encrypts a timestamp: Your computer converts your password into a cryptographic key and uses it to lock (encrypt) the current time.** <br>
**>> Client contacts the KDC: Your computer sends your username and that locked timestamp to the Key Distribution Center (KDC) on the Domain Controller.** <br>
**>> KDC verifies your identity: The KDC looks up your password key in Active Directory, unlocks the timestamp, and confirms it matches the current time (proving you know the password without sending it over the network).** <br>
**>> KDC issues a TGT: The KDC creates a Ticket Granting Ticket (TGT)—your master pass—locks it with its own secret key, and sends it back to your computer.** <br>
**>> Client stores the TGT: Your computer saves this TGT in its temporary memory for the rest of your session (usually 10 hours).** <br>
**>> You request a service: Later, you open a browser or app (the client) to access a resource, like an internal HR website (http://company.local).** <br>
**>> Client builds the SPN: Your browser automatically translates that web address into a Service Principal Name (SPN), such as HTTP/hr.company.local.** <br>
**>> Client asks for a Service Ticket: Instead of asking for your password again, your computer sends your saved TGT (master pass) and the SPN (the service you want) to the KDC.** <br>
**>> KDC checks the TGT and finds the SPN: The KDC unlocks your TGT to verify your session is still valid, then searches Active Directory for the SPN to find which service account runs that HR website.** <br>
**>> KDC creates a Service Ticket: The KDC generates a Service Ticket containing your user details and permissions, and encrypts it using the HR service account's secret password key.** <br>
**>> KDC sends the ticket to your computer: The KDC returns this locked Service Ticket to your computer (your computer cannot read or alter it because it doesn't have the HR service's key).** <br>
**>> Client presents the ticket to the service: Your computer forwards that locked Service Ticket directly to the HR website server.** <br>
**>> Service unlocks the ticket: The HR server uses its own secret key to unlock the ticket, sees your verified identity inside, and trusts that the KDC already checked your credentials.** <br>
**>> Access granted: The HR website opens for you automatically without ever prompting you for a password** <br>
## Domain Controller (DC)
**- A domain controller is a Windows Server that runs Active Directory and acts as the central authority for a network** <br>
**- When someone logs in to any computer in the domain, the DC checks their username and password and decides what they're allowed to access. Instead of creating separate accounts on every PC, you manage everything in one place** <br>
**It provides:** <br>
**- A directory database of users, groups, computers, and other objects (like a phonebook for the network)** <br>
**- Authentication: it verifies who you are, using Kerberos and NTLM** <br>
**- Authorization and policy: it controls who can access what, and applies Group Policy (rules pushed to all computers, such as password rules or blocked settings)** <br>
## smbmap
**- smbmap is a command line tool used to discover and enumerate shares on a computer running on the smb (Server Message Block) protocol** <br>
**- ```smbmap -H axtive.htb -r```** <br>
**- ```smbclient -L //active.htb -U username``` to list the shares** <br>
**- ```smbclient //active.htb/sharename -U username``` to connect to a specific share name** <br>
<img width="567" height="210" alt="image" src="https://github.com/user-attachments/assets/88c3689d-aaeb-4a7f-8cbd-0a8958bc960b" /><br><br>
## impacket
**- ```impacket-GetUserSPNs -request active.htb/username -save -outputfile GetUserSPNs.out``` the GetUserSPNs command is specifically designed to retrive Service Principle Names (SPN) associated with a given service account** <br>
### GetNPUsers.py: It is a specific script within it used to check for accounts that do not require Kerberos pre-authentication..
## Organizational Unit (OU): It is a container or a folder which contains different kind of objects like users, computers, groups, and servers etc...
## Set Up an AD Domain From Scratch
### Goal:
<img width="937" height="257" alt="image" src="https://github.com/user-attachments/assets/0ca07365-438e-4a7e-a043-029ca173449c" /><br>
### Steps to build or set up the AD Domain:
**_> Install Windows server on the VM** <br>
**_> Once u log in a server manager dashboard is being displayed** <br>
**_> In that 
	Go to Manage-> Add roles and features-> Select Server roles** <br>
**_> here we need to choose which all the features or roles of the AD that we need** <br>
**_> We have choosen
	-> AD Domain Services
	-> DNS Server** <br>
**_> After the click on next and install the system** <br>
**_> Click on promote this server to Dc Which mean that we need to set up a domain controller (DC)** <br>
**_> Now add a forest and name the domain with .local extension as we are doing the local domain in here itself and then name the domain name** <br>
**_>  create a pass for the domain and then install the system after that it reboots the machine** <br>
**_> Now after logged-in in windows manager tools there we can see the features of AD that has been installed** <br>
**_> In that go to Users and Computers now create organizational units and we can also create OU in OU** <br>
**_> Under the organizational units(OU) we can create server, users and computers as well** <br>
**_> Now let's create a group under the Users OU and while creating it we have two options i.e, group scope and group type** <br>
<img width="372" height="232" alt="image" src="https://github.com/user-attachments/assets/928a42b7-4fcc-4bb7-aa09-e6a5e5ececac" /><br>
### Group type
#### Security: can be given permissions (files, folders, printers) and can also be used for email. This is the normal choice.
#### Distribution: only for email mailing lists. It can't be given permissions.
### Group scope
#### Domain local: can be used for permissions only in its own domain. Members can come from any domain.
#### Global: members can only come from its own domain. It can be used anywhere in the forest.
#### Universal: members can come from any domain in the forest, and it can be used anywhere in the forest.
**_> In single-domain we generally use Global+Security**<br>









