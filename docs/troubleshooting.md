# Troubleshooting Reports

## 1. Client could not find the domain

Symptoms:
- Ping to the server worked
- Server name resolved
- `nltest /dsgetdc:corp.local` returned `ERROR_NO_SUCH_DOMAIN` (Status 1355)
- `nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.local` returned non-existent domain

Cause:
The client's DNS was not pointing to the domain controller, so it could not find the domain's SRV records.

Fix:
Set the client DNS server to the domain controller (192.168.56.10), created a new client, and joined it to corp.local successfully. Domain user logon verified.

Lesson:
In Active Directory, DNS is how clients find the domain. Client DNS must point to the DC.

## 2. HR group denied access to shared folder

Symptoms:
- IT user could open `\\Srv-dc01\it`
- HR user got "Windows cannot access \\SRV-DC01\it. You do not have permission"

Cause:
HR permission was missing in one of the two permission layers.

Fix:
Checked Share permissions (Advanced Sharing) and NTFS Security permissions. The effective permission is the most restrictive of the two, so HR needed Read in both. After fixing, HR could open the folder and file creation was refused, confirming read-only access.
