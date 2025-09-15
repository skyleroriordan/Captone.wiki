# Hardened Web Server Baseline for Small Schools/Organizations

### Problem Statement

Small K-12 schools and nonprofits often run ad-hoc web servers with weak TLS and minimal logging, leaving them exposed to common web attacks and compliance headaches. They need a secure, reputable baseline that non-experts can deploy and maintain. In short, the problem is the lack of a reproducible defense-in-depth web-server blueprint for small teams.

### Proposed Solution

In the scope of this project, we will build and evaluate an Ansible-automated Nginx baseline that a small team can deploy. The baseline will enable TLS 1.3 with recommended ciphers and HSTS, automate certificate issuance/renewal with Let’s Encrypt/Certbot, and integrate ModSecurity with the OWASP Core Rule Set for generic attack detection. Logs will be shipped to a Wazuh server for alerting and dashboards; a small ruleset will surface suspicious web patterns.

### Scope

* Baseline the environment and reset to a clean Ubuntu LTS image.
* Automate installation and configuration of Nginx, Certbot (for Let’s Encrypt), ModSecurity, and OWASP CRS via Ansible.
* Enable TLS 1.3, HSTS, OCSP stapling, secure headers (CSP, Referrer-Policy, X-Frame-Options), rate limiting,  and log rotation.
* Install and configure the Wazuh agent to ingest Nginx access/error logs; create Wazuh rules/dashboards to surface web-attack patterns.
* Deploy a simple sample site
* Produce documentation:: hardening checklsit and runbook

### References
Mozilla. Server Side TLS / SSL Configuration Generator. [https://ssl-config.mozilla.org/]

Let’s Encrypt. Getting Started (ACME client recommendation: Certbot). 
[Let's Encrypt](https://letsencrypt.org/getting-started/
OWASP® ModSecurity Core Rule Set. CRS Documentation. [https://coreruleset.org/docs/]=

[CRS Project](https://coreruleset.org/docs/

U.S. Government. HTTP Strict Transport Security (HSTS) Guidance. [https://https.cio.gov/hsts/](https://https.cio.gov/hsts/

Wazuh. User Manual (Log Data Collection, Agent Configuration [https://documentation.wazuh.com/current/user-manual/index.html]

