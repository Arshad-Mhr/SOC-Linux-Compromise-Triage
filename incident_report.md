# Incident Report: SSH Brute-Force & Host Compromise (`prod-web-01`)

* **Date:** December 26, 2026
* **Analyst:** SOC Level 1 Analyst
* **Severity:** High
* **Host Affected:** `prod-web-01`
* **Status:** Contained (Pending L2 Forensics & Root Password Reset)

## 1. Executive Summary
A SIEM alert flagged potential SSH brute-force activity on `prod-web-01`. Triage of `logs/auth.log` confirmed multiple failed login attempts from external IP addresses, resulting in a successful **unauthorized `root` login from `185.220.101.4`**. Subsequent host inspection uncovered a hidden world-writable persistence script and an active unauthorized background process. Both threats were documented and contained without deleting forensic evidence.

## 2. Timeline & Key Findings
* **09:10:01 – 09:10:09:** `185.220.101.4` generated 4 failed SSH logins (`admin` and `root`). `198.51.100.23` generated 1 failed login (`test`).
* **09:10:12:** **Compromise confirmed** — `185.220.101.4` successfully authenticated as `root` via password.
* **09:11:00:** Legitimate baseline login observed (`devops` via publickey from `10.0.1.15`).
* **Post-Exploitation Discovery:**
  * Hidden script found via `find`: `./var_tmp/.update_daemon.sh` with `777` (`rwxrwxrwx`) permissions.
  * Malicious background process identified via `ps aux` (`sleep 900`).

## 3. Indicators of Compromise (IoCs)
* **Attacker IPs:** `185.220.101.4` (compromised `root`), `198.51.100.23` (scanning/brute-force)
* **Malicious File:** `var_tmp/.update_daemon.sh` (permissions `777`)
* **Malicious Process:** `sleep 900` (simulated persistence daemon)

## 4. Containment & Remediation Actions
1. **Evidence Preservation:** Extracted and archived log summaries, process snapshots, and socket states in `evidence/`.
2. **File Quarantine:** Locked down `var_tmp/.update_daemon.sh` using `chmod 000` (verified `----------`).
3. **Process Termination:** Located and terminated the unauthorized `sleep 900` process via `kill <PID>`.
4. **Network Check:** Captured active listening sockets using `ss -tulnp` (`evidence/open_ports.txt`).

## 5. Recommendations
* Block `185.220.101.4` and `198.51.100.23` at the perimeter firewall.
* Disable direct `root` SSH login and enforce key-based authentication (`PasswordAuthentication no`).
* Rotate `root` credentials and escalate the preserved `var_tmp/.update_daemon.sh` file to Tier 2/Forensics for static analysis.
