# Findings Report

## Target Information

Target Domain: testphp.vulnweb.com

IP Address: 44.228.249.3

Reverse DNS:
ec2-44-228-249-3.us-west-2.compute.amazonaws.com

Hosting Provider:
Amazon Web Services (AWS)

## Scan Results

### Nmap Service Detection

Command:
nmap -sV testphp.vulnweb.com

Result:
Host is reachable.

All 1000 scanned TCP ports were filtered.

### Nmap Host Discovery

Command:
nmap -Pn testphp.vulnweb.com

Result:
Host is online but all ports are filtered.

### DNS Lookup

Command:
nslookup testphp.vulnweb.com

Result:
Domain successfully resolved to IP address 44.228.249.3.

### WHOIS Lookup

Command:
whois 44.228.249.3

Result:
Target infrastructure is hosted on Amazon Web Services (AWS).

## Risk Assessment

Risk Level: Medium

Reason:
The target host is accessible but protected by filtering mechanisms that prevent direct port discovery.

## Recommendations

1. Review firewall rules regularly.
2. Allow access only to required services.
3. Monitor network traffic.
4. Perform periodic vulnerability assessments.
5. Maintain updated security configurations.

## Conclusion

The target website is online and protected by network filtering mechanisms. DNS and WHOIS information were successfully collected.
