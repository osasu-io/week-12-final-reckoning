# Week 12 — Phase 1 Final Reckoning (TEPP)

## Project Overview
End of Phase 1 capstone for the TKH Innovation Fellowship 2026 Cybersecurity program. Three isolated target networks were provisioned, reconnoitered, exploited, and hardened across four operational phases covering triage, breach simulation, and full-spectrum exploitation.

## Technical Stack
- **OS:** Ubuntu 24.04 (lab server), Alpine Linux (target containers)
- **Tools:** nmap, redis-cli, hydra, john, netcat, curl, iptables, docker, ftp
- **Environment:** Docker containerized target networks across three isolated subnets

## Project Phases
1. **Phase 0 — Reconnaissance:** Full subnet enumeration across 172.100.0.0/24, 172.80.0.0/24, and 172.60.0.0/24 using nmap service detection
2. **Phase 1 — Rapid Triage:** Identified and remediated misconfigurations on three broken servers — unauthenticated Redis, plaintext FTP credentials, and world-writable web root
3. **Phase 2 — The Breach:** Cracked SSH root credentials via John the Ripper, performed forensic auth log analysis, and engineered iptables lockdown rule
4. **Phase 3 — Full Spectrum:** Exploited command injection vulnerability in Python web app, configured reverse shell listener, and applied network-level lockdown

## Portfolio Artifacts
- `tepp_postmortem.md` — Full post-mortem report covering all four phases with APA-style analysis
- `portfolio_audit.md` — Phase 1 skills and lab completion audit
