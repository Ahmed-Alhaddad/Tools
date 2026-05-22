Identify exposed services
Determine technologies used
Map attack surfaces
Feed data into tools like Shodan, Maltego, Spiderfoot
HTTP tech fingerprinting.

nmap --script http-server-header 192.168.1.10

What it does:

Sends HTTP requests to the target.
Reads the Server HTTP response header.
Helps identify web server software and sometimes versions.

Typical output:

80/tcp open  http
| http-server-header:
|   Apache/2.4.57 (Ubuntu)
DNS OSINT

nmap --script dns-brute example.com

What it does:

Performs brute-force subdomain discovery using a built-in wordlist.
Queries DNS records for common hostnames.

Example discoveries:

mail.example.com
dev.example.com
vpn.example.com
api.example.com