# Day 1: Active Directory Fundamentals

## Core concepts
- **Domain**: logical group of users, computers and resources managed centrally by AD
- **Forest**: top-level container; one or more domains sharing a schema and global catalog
- **Trust**: lets users in one domain access resources in another
- **Domain Controller (DC)**: server running AD DS. Stores the AD database (NTDS.dit) incl. all password hashes, so owning the DC = owning the domain
- **Groups to care about**: Domain Admins, Enterprise Admins
- **GPO**: policies pushed from the DC to users/machines (password policy, scripts, restrictions)
- **SYSVOL**: share on the DC holding GPOs and logon scripts. Readable by every authenticated domain user

![AD structure](../images/ad-structure.jpeg)

## Kerberos flow
1. **AS-REQ**: client sends timestamp encrypted with the user's key to prove identity
2. **AS-REP**: DC returns a **TGT**, encrypted with the **krbtgt** account's hash
3. **TGS-REQ**: client presents the TGT and asks for a specific service
4. **TGS-REP**: DC returns a **service ticket**, encrypted with the **service account's** hash
5. **AP-REQ**: client presents the service ticket to the service

![Kerberos flow](../images/kerberos-flow.jpeg)

## Why this matters for attackers
- **Kerberoasting**: any domain user can request a service ticket, and it's encrypted with the service account's hash, so we can crack it offline. Weak service account password = compromise
- **AS-REP roasting**: accounts with pre-auth disabled hand out crackable material without needing credentials
- **krbtgt hash = golden ticket**: forge TGTs for any user
- **SYSVOL is world-readable**: old GPP files can leak credentials (cpassword)

## Detection angle (for Day 12)
- Kerberoasting shows up as Event ID 4769 (watch for RC4 encryption type)
- AS-REP roasting shows up as 4768
- Failed logons / spraying show up as 4625

## Resources
- TryHackMe: Active Directory Basics