# Lateral Movement — Pass-the-Hash with Impacket

Using a captured NTLM hash to execute commands on a remote Windows host, without ever knowing the plaintext password. Builds directly on the Evil-WinRM pass-the-hash from the Attacktive Directory room — same underlying concept (NTLM auth only needs the hash), different tools.

## Why pass-the-hash works

NTLM authentication challenges the client to prove it knows the password *hash*, not the plaintext password itself. If you already have the hash (from a dump like secretsdump), you can respond to that challenge directly — no need to crack it back to plaintext first.

## The three Impacket execution tools

| Tool | Mechanism | Shell type | Noise level |
|---|---|---|---|
| `wmiexec.py` | WMI | Semi-interactive (new process per command) | Low — no service created |
| `psexec.py` | SMB + service creation (classic PsExec clone) | Full interactive shell | High — drops a binary, creates a service |
| `smbexec.py` | SMB + service creation, no binary written to disk | Semi-interactive | Medium |

## Usage

All three take the same hash format: `LM:NTLM` (LM is usually left blank on modern Windows, hence the leading colon).

```bash
impacket-wmiexec -hashes :<ntlm-hash> Administrator@<ip>
impacket-psexec -hashes :<ntlm-hash> Administrator@<ip>
impacket-smbexec -hashes :<ntlm-hash> Administrator@<ip>
```

## Picking the right one in practice

- **Stealth matters (live engagement, avoiding EDR/blue team)** → `wmiexec`, no service artifact left behind.
- **Reliability matters more than stealth (need a solid interactive shell)** → `psexec`, at the cost of leaving a service + dropped binary.
- **Middle ground** → `smbexec`, avoids the disk write but still creates a service.

## Detection angle

- `psexec`/`smbexec` service creation → **Event ID 7045** (new service installed) on the target, a strong indicator of lateral movement.
- WMI-based execution → logged differently, often **Event ID 4688** (process creation) if command-line auditing is enabled — much quieter without that logging turned on.
- Any of these from an account that doesn't normally touch that host is itself a red flag worth alerting on.

## Takeaways

- Pass-the-hash isn't one tool, it's a technique — many tools implement it (Evil-WinRM, Impacket's suite, CrackMapExec/NetExec).
- Tool choice should be deliberate based on noise tolerance, not just "whichever one I remember the syntax for."
- Service creation is a loud, well-logged event — the quietest option isn't always the most reliable one, it's a tradeoff every time.