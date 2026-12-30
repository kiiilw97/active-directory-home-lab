# File Server and Permissions

## What was done
- Created shared folder IT at C:\CompanyData\IT, shared as `\\Srv-dc01\it`
- Removed broad access and granted permissions by group only

## Permissions

| Group | NTFS Permission |
|---|---|
| IT-Group | Modify |
| HR-Group | Read & execute |
| Administrators | Full control |

## Verification from the client
- IT user: folder opens, file creation works
- HR user: folder opens after fixing both Share and NTFS permissions, file creation is refused (read-only as designed)

## Screenshots
![Share properties](../screenshots/file-server/share-properties.jpg)
![NTFS permissions](../screenshots/permissions/share-permissions.jpg)
