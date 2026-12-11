# SMB & LDAP Enumeration — NetExec and ldapsearch

Deeper enumeration beyond `enum4linux`, using tools that come up constantly in real AD engagements: NetExec (formerly CrackMapExec) for SMB, and `ldapsearch` for querying AD directly over LDAP.

## Why these tools

`enum4linux` is a good starting point but is old and limited. NetExec is actively maintained, faster, and has modules for way more than SMB (LDAP, WinRM, MSSQL, RDP). `ldapsearch` goes a level deeper than any wrapper tool — it talks to AD's actual directory protocol directly, which matters when you need to see exactly what's stored on an object (useful later for ACL abuse, Kerberoasting targeting, etc).

## NetExec (nxc) — SMB enumeration

| Command | What it does |
|---|---|
| `nxc smb <ip> -u <user> -p '<pass>'` | Validates credentials, shows OS/domain/signing info. Green `[+]` = success. |
| `nxc smb <ip> -u <user> -p '<pass>' --shares` | Lists shares with read/write access clearly marked per share. |
| `nxc smb <ip> -u <user> -p '<pass>' --users` | Enumerates domain users (pulls from SAM/LDAP, more reliable than enum4linux). |
| `nxc smb <ip> -u <user> -p '<pass>' --groups` | Lists domain groups — good for spotting Domain Admins membership. |
| `nxc smb <ip> -u <user> -p '<pass>' --pass-pol` | Pulls the password policy (lockout threshold, min length) — important before any brute-forcing. |
| `nxc smb <ip> -u '' -p ''` | Tests for a null session (anonymous access) — a classic misconfig check. |

**Note:** NetExec also supports `-H <hash>` instead of `-p` for pass-the-hash, same as Evil-WinRM.

## ldapsearch — raw LDAP queries

LDAP is the actual protocol AD uses under the hood to store and serve directory data (users, groups, computers, OUs). ldapsearch queries it directly instead of going through a wrapper tool.

**Anonymous bind — find the naming context (domain root in LDAP terms):**
```bash
ldapsearch -x -H ldap://<ip> -s base namingcontexts
```
Returns something like `dc=spookysec,dc=local` — needed as the base for every query below.

**Authenticated query — list all user objects:**
```bash
ldapsearch -x -H ldap://<ip> -D "<user>@<domain>" -w '<pass>' -b "dc=spookysec,dc=local" "(objectClass=user)"
```

**Same query, filtered to just usernames (cleaner output):**
```bash
ldapsearch -x -H ldap://<ip> -D "<user>@<domain>" -w '<pass>' -b "dc=spookysec,dc=local" "(objectClass=user)" sAMAccountName
```

**Flags explained:**
- `-x` — simple authentication (vs SASL)
- `-H` — target LDAP server URL
- `-D` — bind DN (the identity authenticating, here just `user@domain` works against AD)
- `-w` — password
- `-b` — search base (where in the directory tree to start searching)
- Last positional arg — the LDAP filter (`(objectClass=user)` = "give me all user objects")

## Why this matters

- NetExec's `--users`/`--groups` output feeds directly into later attacks (Kerberoasting targets, ACL abuse targets).
- An anonymous LDAP bind succeeding is itself a finding — it means unauthenticated users can read the entire directory structure.
- Password policy info (`--pass-pol`) should always be checked before any password spraying, to avoid account lockouts.

## Takeaways

- NetExec is now the standard tool here, enum4linux is mostly legacy at this point.
- ldapsearch's value is seeing the raw directory structure instead of relying on a tool's interpretation of it — matters more once I get into ACL/attribute abuse later.