# GhostLogin

Automated SSH exposure discovery and non-interactive credential verification script built for the Network Research (NX201) final project at Cyberium Simulator.

## What It Does

- Validates a target IP or subnet range and scans for hosts exposing SSH (port 22).
- Tests built-in or user-supplied username/password lists against discovered SSH hosts.
- Executes a single predefined non-interactive verification command on successful logins (without opening an interactive shell or stalling on host-key prompts).
- Writes timestamped audit artifacts under `audit/` (`audit_file`, `audit_error_file`, `scan_audit_file`, and `bf_audit_file`).

## Tools & Stack

- Bash
- Nmap
- sshpass
- Medusa / Hydra
- OpenSSH

## Usage

bash
sudo ./ghostlogin.sh

Enter a valid target IP or subnet, choose built-in or custom credential files, and select the runner.

Project Report & Scope
Full write-up and sanitized screenshots: GhostLogin.pdf (script access per repo/course rules).

Intended strictly for authorized lab networks; remove lab credentials and sensitive outputs before publishing.
