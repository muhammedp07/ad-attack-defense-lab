# Active Directory Attack & Defense

Hands-on writeups covering common Active Directory attack techniques — enumeration, Kerberos abuse, credential attacks, and privilege escalation — plus the detection side (SIEM logging for the same attacks).

## Writeups

| Technique | Writeup |
|---|---|
| AD fundamentals & Kerberos authentication flow | [notes](notes/01-ad-fundamentals.md) |
| AS-REP Roasting, DRSUAPI/DCSync, Pass-the-Hash (full DC compromise) | [writeup](notes/02-attacktive-directory.md) |
| SMB/LDAP enumeration (NetExec, ldapsearch) | [notes](notes/03-smb-ldap-enumeration.md) |
| Password spraying (lockout policy, NetExec, Kerbrute) | [notes](notes/04-password-spraying.md) |
| Lateral movement — pass-the-hash (wmiexec, psexec, smbexec) | [notes](notes/05-lateral-movement-pth.md) |