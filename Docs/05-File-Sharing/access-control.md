# NFS Access Control

Access is controlled by the FreeIPA group identities and the Linux directory permissions/ACLs on FILE01.

| User | Department | Expected access |
|---|---|---|
| `ahmed` | IT | IT only |
| `sara` | HR | HR only |
| `ali` | Finance | Finance only |

Test as each user on WEB01:

1. List and create a file in their own department.
2. Attempt to list or create a file in another department.
3. Confirm own department succeeds and cross-department access is denied.

The lab confirmed this behavior for all three users.
