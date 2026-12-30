# Domain Join

## What was done
- Created a new Windows client in VirtualBox
- Set client DNS to the domain controller (192.168.56.10)
- Joined the client to corp.local
- Verified domain user logon from the client

## Key lesson
The client's DNS must point to the domain controller, not the router. With the wrong DNS, `nltest /dsgetdc:corp.local` returns `ERROR_NO_SUCH_DOMAIN` and the client cannot locate the domain.

## Screenshot
![Client joined to corp.local](../screenshots/domain-join/client-domain-joined.jpg)
