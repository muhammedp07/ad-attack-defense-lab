# Password Spraying

Trying a small number of common/likely passwords against *many* usernames, as opposed to brute-forcing (many passwords against one user). The whole point of spraying is staying under the account lockout threshold while still getting a hit.

## Spraying vs brute-forcing

| | Target | Lockout risk |
|---|---|---|
| **Brute-force** | One user, many passwords | High — quickly trips that one account's lockout counter |
| **Spray** | Many users, one password (repeated across a list) | Low, *if* you respect the lockout window | 

Spraying works because most orgs have a handful of users with weak/seasonal passwords, and trying 1 password across 500 users is statistically more likely to land a hit than hammering one account.

## Step 1 — Check the lockout policy FIRST

Never spray blind. If the lockout threshold is e.g. 3 bad attempts, spraying 5 passwords per user locks out the entire domain — a real-world engagement-ending mistake, not just a technical one.

```bash
nxc smb <ip> -u <user> -p '<pass>' --pass-pol
```

Key numbers to note:
- **Lockout threshold** — how many bad attempts before lockout
- **Lockout duration** — how long the lockout lasts
- **Observation window** — how long the bad-attempt counter persists before resetting

Budget your spray attempts to stay safely under the threshold (e.g. threshold of 5 → spray at most 3 passwords, with time gaps between rounds if doing multiple).

## Step 2 — Build the username list

Reuse enumerated usernames (Kerbrute, NetExec `--users`, enum4linux) from earlier enumeration. Spraying needs real usernames to be worth anything.

## Step 3 — Spray with NetExec

```bash
nxc smb <ip> -u userlist.txt -p 'Password123!'
```

One command, one password, checked against every user in the list. Green `[+]` output = valid credential hit.

Common real-world spray candidates (predictable corporate password patterns):
```bash
nxc smb <ip> -u userlist.txt -p 'Welcome1'
nxc smb <ip> -u userlist.txt -p 'Summer2024!'
nxc smb <ip> -u userlist.txt -p '<CompanyName>123!'
```

## Step 4 — Spray via Kerberos (Kerbrute)

```bash
kerbrute passwordspray -d <domain> --dc <ip> userlist.txt 'Password123!'
```

**Why this matters separately from the SMB spray:** Kerberos pre-auth failures and SMB logon failures generate different Windows event IDs, so this is a different detection footprint. Worth noting both methods in a report rather than just the one you happened to use.

## Detection angle

- Failed SMB/NTLM logons → **Event ID 4625**
- Failed Kerberos pre-auth → **Event ID 4771**
- A spike of either across *many different accounts* from one source IP in a short window is the actual spray signature — much more telling than just counting raw failures. This is the kind of query worth building later in the SIEM lab (Day 12 territory).

## Takeaways

- Lockout policy check is not optional, it's the first step, not an afterthought.
- Spraying trades volume for stealth — fewer attempts per account, broader target list.
- Different protocols (SMB vs Kerberos) leave different log signatures, which matters for both the attacker (evasion) and defender (detection) side of this.