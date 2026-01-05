# Permission Sets

Permission Sets provide fine-grained control over what each permission level can access in the webfront.

Configure them in `IW4MAdminSettings.json` under `Webfront.PermissionSets`.

---

## Format

Permissions use the format: `Component.AccessLevel`

```
ClientIPAddress.Read
Penalty.Write
ConsolePage.Read
```

### Special Characters

| Character | Meaning | Example |
|-----------|---------|---------|
| `*` | All permissions | `"*"` |
| `-` | Remove permission | `"-ConsolePage.Read"` |

---

## Available Components

### Client Data

| Component | Description |
|-----------|-------------|
| `ClientIPAddress` | View client IP addresses |
| `ClientGuid` | View client GUID/XUID |
| `ClientLevel` | View/modify client permission levels |
| `ClientNote` | View/add notes to clients |
| `MetaAliasUpdate` | View alias history updates |

### Pages

| Component | Description |
|-----------|-------------|
| `ProfilePage` | Access player profile pages |
| `HelpPage` | Access help/commands page |
| `ConsolePage` | Access server console |
| `AuditPage` | Access audit log |
| `RecentPlayersPage` | Access recent players list |
| `PrivilegedClientsPage` | Access privileged clients list |
| `BanManagementPage` | Access ban management |
| `AdminMenu` | View admin navigation menu |

### Features

| Component | Description |
|-----------|-------------|
| `Penalty` | View penalties |
| `Interaction` | Access plugin interactions |
| `AdvancedSearch` | Use advanced search features |
| `AuditLogDataDetails` | View detailed audit log data |

---

## Access Levels

| Level | Description |
|-------|-------------|
| `Read` | View/access the component |
| `Write` | Create/modify data |
| `Delete` | Remove data |

---

## Default Configuration

```json
{
  "Webfront": {
    "PermissionSets": {
      "User": [
        "HelpPage.Read",
        "ProfilePage.Read",
        "Interaction.Read"
      ],
      "Trusted": [
        "HelpPage.Read",
        "ProfilePage.Read",
        "Penalty.Read",
        "Interaction.Read",
        "ClientLevel.Read",
        "ConsolePage.Read",
        "PrivilegedClientsPage.Read"
      ],
      "Moderator": [
        "HelpPage.Read",
        "ProfilePage.Read",
        "Penalty.Read",
        "Interaction.Read",
        "ClientLevel.Read",
        "PrivilegedClientsPage.Read",
        "AdminMenu.Read",
        "RecentPlayersPage.Read",
        "ClientNote.Read",
        "ConsolePage.Read",
        "AdvancedSearch.Read"
      ],
      "Administrator": [
        "HelpPage.Read",
        "ProfilePage.Read",
        "Penalty.Read",
        "Interaction.Read",
        "ClientLevel.Read",
        "PrivilegedClientsPage.Read",
        "AdminMenu.Read",
        "RecentPlayersPage.Read",
        "ClientNote.Read",
        "AdvancedSearch.Read",
        "MetaAliasUpdate.Read",
        "ClientGuid.Read",
        "ConsolePage.Read",
        "AuditPage.Read"
      ],
      "SeniorAdmin": ["*"],
      "Owner": ["*"]
    }
  }
}
```

---

## Examples

### No Permissions
```json
"Moderator": []
```

### All Permissions
```json
"Moderator": ["*"]
```

### Specific Read Permission
```json
"Moderator": ["ClientIPAddress.Read"]
```

### Multiple Permissions
```json
"Moderator": [
  "ClientIPAddress.Read",
  "MetaAliasUpdate.Read",
  "Penalty.Read"
]
```

### All Permissions Except One
```json
"Moderator": ["*", "-ConsolePage.Read"]
```
Grants all permissions but removes console access.

### Read and Write
```json
"Administrator": [
  "ClientNote.Read",
  "ClientNote.Write"
]
```

---

## Notes

- Permissions are **not inherited** between levels — each level must explicitly define its permissions
- Use `*` sparingly; prefer explicit permissions for security
- The `-` prefix only works when combined with `*` to exclude specific permissions
