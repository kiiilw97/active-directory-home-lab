# Active Directory Setup

## What was done
- Promoted a new Active Directory forest: corp.local on SRV-DC01 (Windows Server 2025)
- Created OUs for IT, HR, and Sales
- Created two users and one security group per department
- Added both users to their department group

## Structure

| OU | Users | Security Group |
|---|---|---|
| IT | khaled alabdli, yazn alabdli | IT-Group |
| HR | faris alabdli, fras alabdli | HR-Group |
| Sales | amad alabdli, sultan alabdli | Sales-Group |

## Account tasks tested
- Account lockout after repeated wrong passwords, then unlocking in AD Users and Computers
- Password reset to a temporary password with must-change-at-next-logon
- Delegated password reset permission for the IT OU (least privilege)

## Screenshots
![IT OU](../screenshots/active-directory/it-ou.jpg)
![HR OU](../screenshots/active-directory/hr-ou.jpg)
![Sales OU](../screenshots/active-directory/sales-ou.jpg)
