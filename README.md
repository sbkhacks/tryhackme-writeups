# TryHackMe Write-ups

Practical penetration testing write-ups from TryHackMe rooms completed for authorized training and skill development.

The write-ups cover service enumeration, web application security, Linux and Windows privilege escalation, Active Directory fundamentals, network security, password cracking, container and Kubernetes security, vulnerability analysis, and post-exploitation verification.

## Rooms

| Room | Main topic |
| --- | --- |
| Borderlands | Web exploitation, SQL injection, pivoting, routing |
| UltraTech | Command injection, credential recovery, Docker privilege escalation |
| Retro | WordPress enumeration, RDP, Windows privilege escalation |
| Unbaked Pie | Python deserialization, Docker pivoting, OCR injection |
| VulnNet - Internal | SMB, NFS, Redis, rsync, TeamCity |
| Guided Pentest - Web | IDOR, password-reset flaws, file upload, RCE |
| Windows PrivEsc | Windows services, registry, credentials, tokens |
| Linux PrivEsc | Linux sudo, SUID, cron, capabilities, NFS, kernel exploits |
| The Marketplace | Stored XSS, JWT, SQL injection, Docker |
| Kubernetes for Everyone | Grafana traversal, Kubernetes secrets, Git history |
| VulnNet - dotpy | SSTI, pip abuse, Python module hijacking |
| Road | Broken access control, PHP upload, MongoDB, LD_PRELOAD |
| Mr Robot | WordPress enumeration, hidden files, credential recovery |
| WhyHackMe | Stored XSS, PCAP analysis, TLS analysis, CGI RCE |
| Guided Pentest - Infrastructure | UnrealIRCd exploitation and credential discovery |
| VulnNet - Node | Node.js deserialization, npm abuse, systemd |
| Jacob the Boss | JBoss exploitation and SUID abuse |
| Tony the Tiger | Java deserialization and sudo abuse |
| Race Conditions Challenge | TOCTOU, file-system races, shared-state concurrency |
| Moniker Link | CVE-2024-21413 and NTLMv2 challenge-response exposure |
| Crack The Hash Level 2 | Hash identification, wordlists, rules, password cracking |

## Repository Structure

Each room has its own directory containing a `README.md` file:

```text
tryhackme-writeups/
├── Borderlands/
│   └── README.md
├── Linux PrivEsc/
│   └── README.md
├── UltraTech/
│   └── README.md
└── ...
```

Most write-ups follow this structure:

1. Enumeration
2. Analysis
3. Exploitation
4. Privilege Escalation
5. Verification and lessons learned

## Command Format

Commands and relevant output are presented in code blocks, with sensitive information redacted.

Flags, passwords, hashes, tokens, and private keys are intentionally masked.

## Methodology

- Document service enumeration and observed findings.
- Distinguish suspected vulnerabilities from confirmed results.
- Clearly identify the systems and privilege contexts involved.
- Record evidence of the demonstrated security impact.
- Keep assessments within the authorized room scope.
- Clean up temporary files and lab artifacts after completion.

## Disclaimer

These notes are for authorized TryHackMe rooms, personal labs, and educational practice only. Do not test the commands against systems without explicit permission.
