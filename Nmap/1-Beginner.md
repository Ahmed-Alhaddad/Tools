Scan if a host is alive (Ping Scan)

nmap -sn 10.6.6.0/24

Basic Port Scan

nmap 10.6.6.11

Scan Specific Ports

nmap -p 80,443 10.6.6.11

Scan All Ports (1–65535)

nmap -p- 10.6.6.11