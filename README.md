# Active Directory Home Lab

Windows Server 2025 Active Directory and IT Infrastructure home lab built in VirtualBox to practice system administration and technical support tasks for Junior System Administrator, NOC Technician, and IT Infrastructure Support roles.

## Project Overview

This lab simulates a small company domain. I built the domain from scratch, organized users by department, joined a client to the domain, and tested group-based file permissions. The work was done hands-on in the GUI, with troubleshooting documented as problems occurred.

## Environment and Technologies

| Component | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server | Windows Server 2025, SRV-DC01 |
| Domain | corp.local |
| Client | Windows client joined to corp.local |
| Roles | Active Directory Domain Services, DNS |
| Tools | AD Users and Computers, DNS Manager, ping, nslookup, nltest |

## Network Configuration

- VirtualBox host-only network between server and client
- Server host-only IP: 192.168.56.10
- Client DNS points to the domain controller (192.168.56.10), not the router — required for domain discovery

## Active Directory Structure

| OU | Users | Security Group |
|---|---|---|
| IT | khaled alabdli, yazn alabdli | IT-Group |
| HR | faris alabdli, fras alabdli | HR-Group |
| Sales | amad alabdli, sultan alabdli | Sales-Group |

## Users, Groups, and Permissions

Shared folder `\\Srv-dc01\it` (C:\CompanyData\IT):

| Group | Permission |
|---|---|
| IT-Group | Modify |
| HR-Group | Read & execute |

Verified by testing from the client: IT user can create files, HR user can open the folder but file creation is refused.

Also tested: account lockout policy, unlocking a locked account, password reset with must-change-at-next-logon, and delegated password reset for the IT OU (least privilege).

## Troubleshooting

### Client could not find the domain
`nltest /dsgetdc:corp.local` returned `ERROR_NO_SUCH_DOMAIN`, and the `_ldap._tcp.dc._msdcs.corp.local` SRV record did not resolve.

Lesson learned: the client's DNS must point to the domain controller, not the router. Without that, the client cannot locate the domain.

### HR group was denied access to the shared folder
The IT group could open the share, but HR got "You do not have permission".

Fix: checked both Share permissions and NTFS (Security) permissions. The effective permission is the most restrictive of the two, so HR needed Read in both places. After fixing, HR could open the folder but could not create files, as expected.

Full reports: [docs/troubleshooting.md](docs/troubleshooting.md)

## Documentation

- [Active Directory Setup](docs/active-directory-setup.md)
- [Domain Join](docs/domain-join.md)
- [DNS Configuration](docs/dns-configuration.md)
- [File Server and Permissions](docs/file-server-permissions.md)
- [Troubleshooting Reports](docs/troubleshooting.md)

## Screenshots

### Domain Join
![Client joined to corp.local](screenshots/domain-join/client-domain-joined.jpg)

### Active Directory
![IT OU](screenshots/active-directory/it-ou.jpg)
![HR OU](screenshots/active-directory/hr-ou.jpg)
![Sales OU](screenshots/active-directory/sales-ou.jpg)
![IT group members](screenshots/active-directory/it-group-members.jpg)
![HR group members](screenshots/active-directory/hr-group-members.jpg)
![Sales group members](screenshots/active-directory/sales-group-members.jpg)

### DNS
![DNS Manager](screenshots/dns/dns-manager.jpg)

### File Server and Permissions
![Share properties](screenshots/file-server/share-properties.jpg)
![NTFS permissions](screenshots/permissions/share-permissions.jpg)

## Project Status

Completed and verified:
- [x] Active Directory forest promotion (corp.local)
- [x] OUs, users, and security groups for IT, HR, Sales
- [x] Client domain join and domain user logon
- [x] Group-based share permissions tested from client
- [x] Account lockout, unlock, and password reset tested
- [x] Delegated password reset for IT OU tested

Planned:
- [ ] DHCP server role
- [ ] Group Policy (screen lock policy)
- [ ] Backup and restore practice

## Future Improvements

- DHCP scope and client lease testing
- Group Policy objects for password and screen lock policies
- Windows Server Backup and restore test
- Monitoring basics for NOC-style checks
