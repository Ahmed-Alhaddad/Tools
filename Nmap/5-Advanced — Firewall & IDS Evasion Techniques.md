Used only to test your own network’s defenses.

Packet Fragmentation

nmap -f 10.6.6.11

Custom MTU

nmap --mtu 32 10.6.6.11

Decoy Scans

Makes your scan harder to pinpoint.

nmap -D RND:10 10.6.6.11

MAC Address Spoofing

nmap --spoof-mac 0 10.6.6.11

Source Port Trick

Useful when firewalls trust certain ports (e.g., DNS).

nmap --source-port 53 10.6.6.11

Bypass IDS by Slowing Scan

nmap -T1 10.6.6.11