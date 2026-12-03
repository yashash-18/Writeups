# CSRF
## What is CSRF?
**-> Cross-site request forgery (also known as CSRF) is a web security vulnerability that allows an attacker to induce users to perform actions that they do not intend to perform.** <br> 
**-> It allows an attacker to partly circumvent(bypass) the same origin policy, which is designed to prevent different websites from interfering with each other.** <br>
## Impact of a CSRF attack
**-> In a successful CSRF attack, the attacker causes the victim user to carry out an action unintentionally**<br>
**-> This might be to change the email address on their account, to change their password, or to make a funds transfer**<br>
**-> If the compromised user has a privileged role then the attacker might be able to take full control of all the application's data and functionality**<br>
## For a CSRF attack to be possible, three key conditions must be in place:
### -> A relevant action: There is an action within the application that the attacker has a reason to induce. This might be a privileged action (such as modifying permissions for other users or such as changing the user's own password).
### -> Cookie-based session handling: Performing the action involves issuing one or more HTTP requests, and the application relies solely on session cookies to identify the user who has made the requests.
### -> No unpredictable request parameters: The requests that perform the action do not contain any parameters whose values the attacker cannot determine or guess.

# noPac
**-> NoPac is a Windows Active Directory privilege escalation vulnerability that allows an attacker with low-level domain access to potentially gain Domain Administrator privileges** <br>
### NoPac uses two vulnerabilities:
**It combines two CVEs:** <br>
**1. CVE-2021-42278 – SAM Account Name Spoofing: Allows an attacker to manipulate a computer account's name to impersonate a Domain Controller.** <br>
**2. CVE-2021-42287 – Kerberos PAC Vulnerability: Allows the attacker to exploit a flaw in Kerberos ticket validation to obtain elevated privileges.** <br>
### How to prevent NoPac?
**-> Install Microsoft's security patches for both CVEs**<br>
**-> Keep Domain Controllers updated**<br>
**-> Monitor suspicious computer-account name changes**<br>

