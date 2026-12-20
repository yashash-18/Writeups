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
<img width="700" height="192" alt="image" src="https://github.com/user-attachments/assets/5c0847ae-f92a-4be6-b082-b59dbd79380e" /><br>
**- Now check for any share that we have the access to** <br>
<img width="942" height="251" alt="image" src="https://github.com/user-attachments/assets/7a521c79-757d-4caa-bdb2-2a1702bf509e" /><br>
**- Found a text file as using cat cant read that file which mean we dont have the read access, so using ```get``` we can get the file to wherever we had started smbclient it is being stored there** <br>
<img width="540" height="140" alt="image" src="https://github.com/user-attachments/assets/3e7c9efe-8505-44bb-9294-f5cce3668ac8" /><br>
**- Using ```secretsdump.py``` it dumps every single credential in the Active Directory domain** <br>
**- Ran ```secretsdump.py spookysec.local/backup:backup2517860@10.48.154.251``` and we get all the available details of the user in the Active Directory domain.The backup account had DRSUAPI replication right** <br>
<img width="936" height="810" alt="image" src="https://github.com/user-attachments/assets/f55d8ee7-d74b-47d0-80b9-c31f10fc5d70" /><br>
**- Found the Administrators NT Hash and also other users hash as well** <br>
**- Now Since we got the Administrator NT hash from the DC dump, lets run Evil-WinRM tool to get an interactive PowerShell session** <br>
<img width="785" height="742" alt="image" src="https://github.com/user-attachments/assets/6980ecb4-76d2-4378-a4af-8906d5b57961" /><br>
### Found the Flag of the Administrator account✅ 
**- As we have administrator access directly now try getting into every users account and find the flag of each user..** <br>
<img width="852" height="842" alt="image" src="https://github.com/user-attachments/assets/05af0486-fb18-43b9-afc1-ea17dc2d9d89" /><br>
### Found the Flag of the svc-admin and backup account as well✅ 











