# diy-honeypot
 A deceptive cybersecurity honeypot designed to attract, detect, and analyze malicious activity targeting web applications and network infrastructure. This project simulates vulnerable endpoints, login pages, and APIs to lure attackers while safely capturing their actions for intelligence and research.

# Honeypot Telemetry Lab

Honeypot Telemetry Lab is a lightweight honeypot designed to attract, log, and analyze malicious traffic against fake SSH and web endpoints. It is built as a practical blue-team project to generate real attack telemetry for detection engineering and SOC practice.

Key features:
- Simulated SSH and HTTP/REST endpoints that look like real services but are safe decoys.
- Centralized logging of attacker IPs, requests, commands, and basic metadata to local files or a SIEM/ELK stack.
- Docker-based deployment so you can spin up the honeypot quickly on a VPS, home lab, or cloud instance.
- Simple dashboard/notebooks for exploring attack patterns, brute-force attempts, and common payloads.

Use cases:
- Building detection rules and alerts in a SIEM from real-world attacker behavior.
- Practicing log analysis and incident triage with self-generated data.
- Demonstrating hands-on experience with honeypots, logging pipelines, and threat intel in a cybersecurity portfolio.
