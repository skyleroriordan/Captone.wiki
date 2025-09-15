# Hardened Web Server Baseline for Small Schools/Organizations

### Problem Statement

Small K-12 schools and nonprofits often run ad-hoc web servers with weak TLS and minimal logging, leaving them exposed to common web attacks and compliance headaches. They need a secure, reputable baseline that non-experts can deploy and maintain. In short, the problem is the lack of a reproducible defense-in-depth web-server blueprint for small teams.

### Proposed Solution

Build an Nginx server automated with Ansible that enables TLS 1.3, ModSecurity + OWASP, HSTS/OCSP stapling, rate limiting, secure headers (X-Frame options, CSP, etc.), log shipping to Wazuh, and basic alerting (email and/or Slack). 

### Scope

* Ansible roles to install/configure Nginx, Certbot, ModSecurity + OWASP; systemd hardening; log rotation.

* Sample site and security scans (sslscan/testssl.sh).

* Wazuh agent setup + rules to surface web attack patterns; dashboards (Kibana/Opensearch).

* Documentation: runbook, baseline benchmarks (before/after).

### References
