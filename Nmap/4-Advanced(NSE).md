NSE lets you automate:

Vulnerability scans
Web scanning
Brute forcing (in authorized tests)
Malware detection
Default scripts

nmap -sC 10.0.6.11

Vulnerability scripts

nmap --script vuln 10.6.6.11
Nmap Scripting Engine (NSE) (Nmap Scripting Engine)
HTTP enumeration scripts

nmap --script http-headers,http-title,http-methods 10.6.6.11

SMB vulnerability checks

nmap --script smb-vuln* 10.6.6.11

This command runs Nmap NSE scripts that check for known SMB-related vulnerabilities on the target host.

What it typically checks for:

SMB protocol weaknesses
Misconfigurations
Historical Windows SMB CVEs
Anonymous access issues
Remote code execution vulnerabilities

Common NSE scripts matched by smb-vuln* may include:

Script	Purpose
smb-vuln-ms17-010	Checks for EternalBlue / WannaCry vulnerability
smb-vuln-ms08-067	Checks classic Windows Server service RCE
smb-vuln-cve2009-3103	SMBv2 negotiation vulnerability
smb-vuln-conficker	Detects Conficker worm exposure
smb-vuln-regsvc-dos	Checks a registry service DoS flaw