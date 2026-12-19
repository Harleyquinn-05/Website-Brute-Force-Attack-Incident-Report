# Security Incident Report

## Section 1: Identify the Network Protocols Involved

The protocols identified in the supplied tcpdump packet capture are DNS, TCP, and HTTP.

- **DNS (Domain Name System):** The client requests the IP address for `yummyrecipesforme.com`; later it requests the IP address for `greatrecipesforme.com`.
- **TCP (Transmission Control Protocol):** The client and server establish a connection using the three-way handshake: SYN, SYN-ACK, ACK.
- **HTTP (Hypertext Transfer Protocol):** The browser sends an `HTTP: GET / HTTP/1.1` request to the website over port 80.

## Section 2: Document the Incident

### Summary
The website `yummyrecipesforme.com` was compromised after a former employee conducted a brute-force attack against the administrative account. The account was still using a default password, and no control was in place to limit repeated login attempts. The attacker obtained access to the admin panel, modified the website source code to add JavaScript that prompted visitors to download an executable, and changed the administrator password, locking out the website owner.

### Discovery
Several customers contacted the helpdesk and reported that the website prompted them to download a file to access free recipes. After running the file, their browser address changed to `greatrecipesforme.com`, and their computers reportedly became slower. The owner was unable to log into the admin panel and contacted the hosting provider.

### Investigation and Observed Network Sequence
The analyst created a sandbox environment and captured traffic using tcpdump while visiting the website.

1. The client sent a DNS query for `yummyrecipesforme.com`.
2. The DNS server returned an IP address for that domain.
3. The client established a TCP connection to the website; the capture showed SYN, SYN-ACK, and ACK flags.
4. The browser sent an HTTP/1.1 GET request to retrieve the webpage.
5. After the suspicious executable ran, the client sent a DNS query for `greatrecipesforme.com`.
6. The DNS server returned an IP address for the second domain.
7. The client established a TCP connection to `greatrecipesforme.com` and sent an HTTP GET request.

### Findings
Website source-code inspection revealed JavaScript added to prompt visitors to download an executable. Analysis of the downloaded file identified a script that redirected visitors from `yummyrecipesforme.com` to `greatrecipesforme.com`. The incident was attributed to a brute-force attack enabled by the default administrative password and the lack of failed-login controls.

### Impact
- The website's source code and integrity were compromised.
- Visitors were exposed to a malicious executable and fraudulent redirection.
- Customers reported slower computer performance after running the file.
- The website owner lost administrative access after the password was changed.

### Sources of Evidence
- Supplied tcpdump traffic log.
- Supplied “How to read the tcpdump traffic log” supporting document.
- Incident scenario and customer helpdesk reports.
- Website source-code inspection and downloaded-file analysis as described in the scenario.

## Section 3: Recommend One Remediation for Brute-Force Attacks

### Recommendation: Limit Failed Login Attempts
Implement an account lockout policy that temporarily locks an administrative account after a defined number of consecutive failed login attempts (for example, five attempts), with a defined lockout period.

This control reduces the number of password guesses an attacker can make in a short time and makes brute-force attempts less effective. The organization should also ensure default credentials are replaced during setup; however, the selected remediation for this section is the failed-login attempt limit.
