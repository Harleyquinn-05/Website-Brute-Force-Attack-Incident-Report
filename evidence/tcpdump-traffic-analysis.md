# tcpdump Traffic Analysis

## DNS: Initial Domain Resolution
The capture shows the client requesting an A record for `yummyrecipesforme.com`. The DNS response supplies the domain's IP address.

Example log pattern:
```text
your.machine.52444 > dns.google.domain: A? yummyrecipesforme.com
dns.google.domain > your.machine.52444: ... A 203.0.113.22
```

## TCP: Connection Establishment
The client connects to `yummyrecipesforme.com.http` (HTTP commonly uses port 80). The capture shows:
- `[S]` — SYN, connection start
- `[S.]` — SYN-ACK, server response
- `[.]` — ACK, client acknowledgment

This is the TCP three-way handshake.

## HTTP: Webpage Request
The packet capture contains:
```text
HTTP: GET / HTTP/1.1
```
This indicates the browser requests the homepage using HTTP/1.1.

## DNS and TCP/HTTP After Redirection
The client subsequently requests DNS resolution for `greatrecipesforme.com`. The DNS response provides an IP address, after which the client opens a TCP connection and sends another HTTP GET request to the new domain.

## Interpretation
The traffic sequence is consistent with the scenario's observed redirect from the original website to a fraudulent domain after the suspicious executable was run. DNS, TCP, and HTTP are all observed in the supplied packet capture.

## Source
Course-provided tcpdump log and the “How to read the tcpdump traffic log” document. This is analysis of provided evidence, not a newly captured live traffic session.
