# Attacktive Directory 
## Nmap
<img width="1295" height="487" alt="image" src="https://github.com/user-attachments/assets/b0230b93-50d0-425f-90fb-fef1e5ad6813" /><br>
**- Ran ```enum4linux -a ip_addr``` and found a domain name** <br>
<img width="797" height="126" alt="image" src="https://github.com/user-attachments/assets/4a2a694a-8eef-4cf8-bcba-a775525693b8" /><br>
**- Done Kerberos enumeration to find the usernames** <br>
<img width="660" height="397" alt="image" src="https://github.com/user-attachments/assets/8fa2d4a0-fdde-43d3-a024-c5258166e16b" /><br>
**- GetNPUsers.py is used for AS-REP Roasting in Active Directory and also to find accounts that have Kerberos pre-authentication disabled and requesting an encrypted ticket (TGT) hash for them that you can crack offline.** <br>
<img width="956" height="280" alt="image" src="https://github.com/user-attachments/assets/8cfb8b88-ca5a-4ba4-a0fa-ecbff1e1e915" /><br>
**- We cracked and found the password using hashcat where the ```user=svc-admin``` and ```pass=management2005```** <br>
<img width="947" height="667" alt="image" src="https://github.com/user-attachments/assets/11d99531-cb94-402f-b71a-916276165030" /><br>
**- Now using smbclient lets find the shares of that user in that domain** <br>


