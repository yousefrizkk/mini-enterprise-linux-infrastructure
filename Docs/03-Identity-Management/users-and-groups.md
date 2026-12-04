# Central Users and Groups

Department groups:

| Group | User |
|---|---|
| `it` | `ahmed` |
| `hr` | `sara` |
| `finance` | `ali` |

The users and groups were created in FreeIPA and managed centrally.

Useful commands:

```bash
ipa group-find
ipa user-find
ipa group-show it
ipa user-show ahmed
```

The numeric IDs are assigned by FreeIPA. Do not hard-code IDs from one lab installation into a new environment.
