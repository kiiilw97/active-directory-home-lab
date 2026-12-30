# Active Directory Home Lab

A home lab I built in VirtualBox to practice Windows Server administration and technical support tasks.

## Environment
- Windows Server 2025 (Domain Controller: SRV-DC01)
- Domain: corp.local
- Windows client joined to the domain
- VirtualBox host-only network

## What I built
- Promoted a new Active Directory forest (corp.local)
- Created OUs for IT, HR, and Sales
- Created users and a security group for each department
- Joined a Windows client to the domain and tested domain user logon
- Created a shared folder with group-based permissions:
  - IT group: Modify
  - HR group: Read only
- Tested account lockout, unlocking an account, and password reset with must-change-at-next-logon
- Tested delegated password reset for the IT OU (least privilege)

## Problems I faced and solved
### Client could not find the domain
`nltest /dsgetdc:corp.local` returned `ERROR_NO_SUCH_DOMAIN`, and the `_ldap._tcp.dc._msdcs.corp.local` SRV record did not resolve.

Lesson learned: the client's DNS must point to the domain controller, not the router. Without that, the client cannot locate the domain.

### HR group was denied access to the shared folder
The IT group could open the share, but HR got "You do not have permission".

Fix: checked both Share permissions and NTFS (Security) permissions. The effective permission is the most restrictive of the two, so HR needed Read in both places. After fixing, HR could open the folder but could not create files, as expected.

## Skills practiced
Active Directory Users and Computers, DNS basics, user and group management, OUs, share and NTFS permissions, account lockout policy, password reset, troubleshooting with ping, nslookup, and nltest.

## Next steps
- DHCP server role
- Group Policy (screen lock policy)
- Backup and restore practice

## Screenshots

Client joined to the corp.local domain:

![Client joined to the domain](screenshots/client-domain-joined.jpg)

IT organizational unit:

![IT OU](screenshots/it-ou.jpg)

HR organizational unit:

![HR OU](screenshots/hr-ou.jpg)

Sales organizational unit:

![Sales OU](screenshots/sales-ou.jpg)

DNS Manager on the domain controller:

![DNS Manager](screenshots/dns-manager.jpg)

Shared folder permissions:

![Share permissions](screenshots/share-permissions.jpg)
