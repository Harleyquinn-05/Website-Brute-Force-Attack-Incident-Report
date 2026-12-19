# Website Brute Force Attack – Security Incident Report

## Project Overview
A security incident investigation of the fictional cooking website `yummyrecipesforme.com`. The investigation uses a provided tcpdump traffic log to identify DNS, TCP, and HTTP activity, document a malicious redirect to `greatrecipesforme.com`, and recommend a control to reduce brute-force attacks.

## Objectives
- Identify network protocols in the packet capture.
- Interpret DNS lookups, TCP connection establishment, and HTTP GET requests.
- Document the incident, evidence, impact, and likely attack path.
- Recommend one practical brute-force mitigation.

## Incident Summary
A former employee gained access to the website's administrative panel by repeatedly guessing the default administrator password. The attacker modified the site's source code to prompt visitors to download a malicious executable. When the executable ran, it redirected visitors to `greatrecipesforme.com`. Customers reported unexpected downloads, browser redirection, and slower computer performance. The site owner was locked out after the attacker changed the administrator password.

## Protocols Identified
- **DNS:** Resolves the website domain names to IP addresses.
- **TCP:** Establishes connections using the SYN, SYN-ACK, ACK handshake.
- **HTTP:** Carries the HTTP/1.1 GET request over port 80.

## Evidence
See [`evidence/tcpdump-traffic-analysis.md`](evidence/tcpdump-traffic-analysis.md).

## Incident Report
See [`incident-report/security-incident-report.md`](incident-report/security-incident-report.md).

## Remediation
See [`remediation/brute-force-prevention.md`](remediation/brute-force-prevention.md).

## Evidence Sources
- Coursera activity scenario and supplied tcpdump traffic log.
- Supplied reading: “How to read the tcpdump traffic log.”

## Scope and Disclaimer
This is a course-based, simulated incident investigation. No real website was tested, and no malware was executed as part of this GitHub repository.
