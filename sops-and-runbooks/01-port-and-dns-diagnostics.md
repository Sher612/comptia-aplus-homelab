# Lab 01: Port & DNS Diagnostic Runbook (CompTIA A+ Core 1 - Domain 2.0) 

## Objective 
Verify DNS resolution (Port 53) and test open vs. blocked TCP ports (HTTPS Port 443 vs. Telnet Port 23) from a macOS workstation. 

## Diagnostic OutputsServer:		192.168.1.1
Address:	192.168.1.1#53

Non-authoritative answer:
Name:	github.com
Address: 140.82.114.4

Connection to github.com port 443 [tcp/https] succeeded!
nc: connectx to github.com port 23 (tcp) failed: Operation timed out
