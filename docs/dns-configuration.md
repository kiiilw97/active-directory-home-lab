# DNS Configuration

## What was done
- DNS role installed with Active Directory on SRV-DC01
- Forward lookup zone: corp.local
- Verified records in DNS Manager, including host (A) records for the server and client

## Troubleshooting note
During the rebuild, the `_ldap._tcp.dc._msdcs.corp.local` SRV record did not resolve from the client. The root cause was the client DNS setting; pointing the client to the domain controller fixed domain discovery.

## Screenshot
![DNS Manager](../screenshots/dns/dns-manager.jpg)
