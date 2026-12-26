# Linux Compromise Triage & Incident Response (`prod-web-01`)

A hands-on **SOC Level 1 (Blue Team)** investigation simulating an SSH brute-force attack followed by post-exploitation persistence on a Linux server. Conducted in a Kali Linux lab environment.

## Scenario
A SIEM alert flagged suspicious SSH authentication activity on `prod-web-01`. The objective was to triage logs, identify Indicators of Compromise (IoCs), hunt for hidden persistence mechanisms, contain active threats without destroying forensic evidence, and deliver an executive incident report.

## Tools & Commands Used
* **Log Analysis & Parsing:** `grep`, `grep -oE`, `awk`, `sort`, `uniq -c`
* **Filesystem & Permission Hunting:** `ls -la`, `find`, `chmod`
* **Process & Network Triage:** `ps aux`, `kill`, `ss -tulnp`

## Key Findings
* **Confirmed Compromise:** `185.220.101.4` generated 4 failed SSH login attempts before successfully authenticating as `root` via password.
* **Additional Recon:** `198.51.100.23` generated 1 failed login attempt (`test`).
* **Persistence Found & Quarantined:** Hidden script `./var_tmp/.update_daemon.sh` discovered with world-writable/executable (`777`) permissions and quarantined via `chmod 000`.
* **Active Process Terminated:** Unauthorized background daemon (`sleep 900`) located via `ps aux` and stopped via `kill`.

## Repository Contents
* [`incident_report.md`](./incident_report.md) — Full SOC Level 1 Incident Report with timeline, IoCs, containment steps, and remediation recommendations.
* [`logs/`](./logs/) — Simulated `auth.log` analyzed during the investigation.
* [`evidence/`](./evidence/) — Preserved command outputs (ranked attacker IPs, accepted logins, suspicious file paths, quarantine verification, process snapshot, and open ports).

## Next Steps / Hardening Recommendations
* Block `185.220.101.4` and `198.51.100.23` at the perimeter firewall.
* Disable direct `root` SSH login and enforce key-based authentication.
* Escalate the preserved `.update_daemon.sh` script to Tier 2/Forensics for static analysis.
