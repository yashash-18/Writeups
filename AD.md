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

