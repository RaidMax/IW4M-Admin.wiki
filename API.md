# WebfrontCore API Documentation

Complete reference documentation for all WebfrontCore REST API endpoints, including authorization policies, request parameters, and response objects.

---

## Table of Contents

- [Authentication](#authentication)
- [Authorization Policies](#authorization-policies)
- [Controllers](#controllers)
  - [AdminController](#admincontroller)
  - [ClientController](#clientcontroller)
  - [ConfigurationController](#configurationcontroller)
  - [ConsoleController](#consolecontroller)
  - [InformationController](#informationcontroller)
  - [InteractionController](#interactioncontroller)
  - [NavigationController](#navigationcontroller)
  - [PenaltyController](#penaltycontroller)
  - [ServerController](#servercontroller)
  - [StatsController](#statscontroller)
  - [AccountController](#accountcontroller)
- [Common Objects](#common-objects)
- [Sensitive Data Filtering](#sensitive-data-filtering)

---

## Authentication

The API uses cookie-based authentication with ASP.NET Core Identity. To authenticate:

1. **Login** via `POST /api/client/{clientId}/login` with password in request body
2. **Session cookie** is returned and must be included in subsequent requests
3. **Logout** via `POST /logout`

Alternative authentication via form-based login at `/Account/Login`.

---

## Authorization Policies

| Policy | Description |
|--------|-------------|
| `Permissions.AuditPage.Read` | View audit logs |
| `Permissions.BanManagementPage.Read` | View ban management data |
| `Permissions.PrivilegedClientsPage.Read` | View privileged clients list |
| `Permissions.ConsolePage.Read` | Execute console commands |
| `Permissions.Penalty.Read` | View penalties |
| `Owner` role | Full configuration management access |

---

## Controllers

---

### AdminController

**Base Route:** `api/admin`  
**Controller Authorization:** `[Authorize]` (authenticated users required)

#### GET `/api/admin/audit`

Retrieves paginated audit log entries.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `offset` | `int` | Query | No | Number of items to skip (default: 0) |
| `count` | `int` | Query | No | Number of items to return (default: 50) |
| `filter` | `string` | Query | No | Filter query string |
| `direction` | `SortDirection` | Query | No | Sort direction: `Ascending` or `Descending` |
| `sortColumn` | `string` | Query | No | Column to sort by |
| `before` | `DateTime?` | Query | No | Filter entries before this date |
| `after` | `DateTime?` | Query | No | Filter entries after this date |

**Authorization:** `Permissions.AuditPage.Read`

**Response:** `IList<AuditInfo>`

```json
[
  {
    "originName": "string",
    "originId": 0,
    "targetName": "string",
    "targetId": 0,
    "when": "2024-01-01T00:00:00Z",
    "action": "string",
    "data": "string",
    "oldValue": "string",
    "newValue": "string"
  }
]
```

---

#### GET `/api/admin/bans`

Retrieves paginated ban information.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `offset` | `int` | Query | No | Number of items to skip |
| `count` | `int` | Query | No | Number of items to return |
| `clientName` | `string` | Query | No | Filter by client name |
| `clientGuid` | `string` | Query | No | Filter by client GUID |
| `clientId` | `int?` | Query | No | Filter by client ID |
| `clientIP` | `string` | Query | No | Filter by client IP |

**Authorization:** `Permissions.BanManagementPage.Read`

**Response:** `ResourceQueryHelperResult<BanInfo>`

```json
{
  "totalResultCount": 100,
  "retrievedResultCount": 10,
  "results": [
    {
      "clientName": "string",
      "clientId": 0,
      "ipAddress": 0,
      "networkId": 0,
      "game": "IW4",
      "attachedPenalty": { /* PenaltyInfo */ },
      "associatedPenalties": [ /* PenaltyInfo[] */ ]
    }
  ]
}
```

---

#### GET `/api/admin/alerts`

Retrieves all active alerts.

**Authorization:** Authenticated

**Response:** `IEnumerable<AlertState>`

---

#### POST `/api/admin/alerts/{id}/dismiss`

Dismisses a specific alert.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `id` | `Guid` | Route | Yes | Alert ID to dismiss |

**Authorization:** Authenticated

**Response:** `200 OK`

---

#### POST `/api/admin/alerts/dismiss/all`

Dismisses all alerts.

**Authorization:** Authenticated

**Response:** `200 OK`

---

#### GET `/api/admin/reports`

Retrieves all server reports.

**Authorization:** Authenticated

**Response:** `IEnumerable<ServerReportsInfo>`

```json
[
  {
    "id": 0,
    "name": "Server Name",
    "reports": [
      {
        "target": { "name": "string", "clientId": 0 },
        "origin": { "name": "string", "clientId": 0 },
        "reason": "string",
        "reportedOn": "2024-01-01T00:00:00Z"
      }
    ]
  }
]
```

---

### ClientController

**Base Route:** `api/client`  
**Controller Authorization:** None (per-endpoint)

#### GET `/api/client/search`

Searches for clients based on various criteria.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `clientName` | `string` | Query | No | Client name to search |
| `isExactClientName` | `bool` | Query | No | Exact name match |
| `clientIp` | `string` | Query | No | Client IP address |
| `isExactClientIp` | `bool` | Query | No | Exact IP match |
| `clientGuid` | `string` | Query | No | Client GUID/NetworkId |
| `clientLevel` | `Permission` | Query | No | Filter by permission level |
| `gameName` | `Game` | Query | No | Filter by game |
| `clientConnected` | `DateTime?` | Query | No | Filter by connection date |
| `direction` | `SortDirection` | Query | No | Sort direction |
| `sortColumn` | `string` | Query | No | Column to sort by |
| `offset` | `int` | Query | No | Number of items to skip |
| `count` | `int` | Query | No | Number of items to return |

**Authorization:** None

**Response:** `IEnumerable<ClientResourceResponse>`

```json
[
  {
    "clientId": 0,
    "aliasId": 0,
    "linkId": 0,
    "currentClientName": "string",
    "matchedClientName": "string",
    "currentClientIp": 0,
    "matchedClientIp": 0,
    "clientCountryCode": "US",
    "clientCountryDisplayName": "United States",
    "clientLevel": "User",
    "clientLevelValue": 0,
    "lastConnection": "2024-01-01T00:00:00Z",
    "firstConnection": "2024-01-01T00:00:00Z",
    "game": "IW4"
  }
]
```

---

#### GET `/api/client/privileged`

Retrieves all privileged clients grouped by permission level.

**Authorization:** `Permissions.PrivilegedClientsPage.Read`

**Response:** `Dictionary<Permission, IList<ClientInfo>>`

---

#### GET `/api/client/{clientId}`

Retrieves basic client information.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `clientId` | `int` | Route | Yes | Client ID |

**Authorization:** None

**Response:** `ClientInfoResult`

---

#### GET `/api/client/{clientId}/profile`

Retrieves detailed client profile information.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `clientId` | `int` | Route | Yes | Client ID |
| `metaFilterType` | `MetaType?` | Query | No | Filter meta by type |

**Authorization:** None

**Response:** `PlayerInfo`

```json
{
  "name": "string",
  "game": "IW4",
  "clientId": 0,
  "level": "User",
  "tag": "string",
  "levelInt": 0,
  "ipAddress": "string",
  "networkId": 0,
  "aliases": [ /* ProfileMetaEntry[] */ ],
  "ips": [ /* ProfileMetaEntry[] */ ],
  "hasActivePenalty": false,
  "activePenaltyType": "string",
  "authenticated": false,
  "meta": [ /* InformationResponse[] */ ],
  "online": false,
  "timeOnline": "string",
  "lastConnection": "2024-01-01T00:00:00Z",
  "linkedAccounts": {},
  "zScore": 0.0,
  "connectProtocolUrl": "string",
  "currentServerName": "string",
  "geoLocationInfo": { /* GeoLocationInfo */ },
  "noteMeta": { /* ClientNoteMetaResponse */ },
  "interactions": [ /* InteractionInfo[] */ ],
  "score": 0,
  "kills": 0,
  "deaths": 0,
  "ping": 0
}
```

---

#### GET `/api/client/{clientId}/meta`

Retrieves paginated client metadata.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `clientId` | `int` | Route | Yes | Client ID |
| `count` | `int` | Query | Yes | Number of items |
| `offset` | `int` | Query | Yes | Items to skip |
| `startAt` | `long?` | Query | No | Unix timestamp to start from |
| `metaType` | `MetaType?` | Query | No | Filter by meta type |

**Authorization:** None

**Response:** `IEnumerable<BaseMetaResponse>`

---

#### POST `/api/client/{clientId}/login`

Authenticates a client.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `clientId` | `int` | Route | Yes | Client ID |
| `password` | `string` | Body | Yes | Password or token |

**Request Body:**
```json
{
  "password": "string"
}
```

**Authorization:** None

**Response:** `200 OK` on success, `401 Unauthorized` on failure

---

#### POST `/logout`

Logs out the current authenticated user.

**Authorization:** None

**Response:** `200 OK`

---

### ConfigurationController

**Base Route:** `api/configuration`  
**Controller Authorization:** `[Authorize(Roles = "Owner")]`

#### GET `/api/configuration/files`

Retrieves list of configuration files.

**Authorization:** Owner role

**Response:** `IEnumerable<ConfigurationFileInfo>`

---

#### POST `/api/configuration/files/{fileName}`

Saves a configuration file.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `fileName` | `string` | Route | Yes | Configuration file name |

**Request Body:**
```json
{
  "fileName": "string",
  "fileContent": "string"
}
```

**Authorization:** Owner role

**Response:** `204 No Content` on success

---

### ConsoleController

**Base Route:** `api/console`

#### POST `/api/console/execute`

Executes a console command on a server.

**Request Body:**
```json
{
  "serverId": "string",
  "command": "string"
}
```

**Authorization:** `Permissions.ConsolePage.Read`

**Response:** `IEnumerable<CommandResponseInfo>`

```json
[
  {
    "response": "string",
    "clientId": 0
  }
]
```

---

### InformationController

**Base Route:** `api/information`  
**Controller Authorization:** None

#### GET `/api/information/about`

Retrieves community information and rules.

**Response:** `AboutInfo`

```json
{
  "communityInformation": { /* CommunityInformationConfiguration */ },
  "globalRules": ["string"],
  "serverRules": [
    {
      "serverName": "string",
      "rules": ["string"]
    }
  ]
}
```

---

#### GET `/api/information/help`

Retrieves available commands grouped by category.

**Response:** `List<CommandGroupInfo>`

```json
[
  {
    "name": "Category Name",
    "commands": [
      {
        "name": "string",
        "alias": "string",
        "description": "string",
        "minimumPermission": "User",
        "syntax": "!command <param>"
      }
    ]
  }
]
```

---

#### GET `/api/information/stats`

Retrieves system statistics.

**Response:** `SystemInfo`

```json
{
  "totalConnectedClients": 0,
  "totalClientSlots": 0,
  "totalTrackedClients": 0,
  "totalRecentClients": {
    "value": 0,
    "time": "2024-01-01T00:00:00Z",
    "startAt": "2024-01-01T00:00:00Z",
    "endAt": "2024-01-01T00:00:00Z"
  },
  "maxConcurrentClients": {
    "value": 0,
    "time": "2024-01-01T00:00:00Z"
  },
  "uptime": "00:00:00"
}
```

---

### InteractionController

**Base Route:** `api/interaction`

#### GET `/api/interaction/{interactionName}`

Renders a dynamic interaction.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `interactionName` | `string` | Route | Yes | Interaction identifier |
| `*` | `string` | Query | No | Dynamic meta parameters |

**Authorization:** None (interaction-specific authorization may apply)

**Response:** `InteractionResponse`

```json
{
  "title": "string",
  "content": "string",
  "interactionType": "string",
  "displayMeta": "string"
}
```

---

### NavigationController

**Base Route:** `api/navigation`

#### GET `/api/navigation`

Retrieves navigation menu data.

**Response:** `NavigationInfo`

---

### PenaltyController

**Base Route:** `api/penalty`

#### GET `/api/penalty`

Retrieves paginated penalties.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `offset` | `int` | Query | No | Items to skip (default: 0) |
| `count` | `int` | Query | No | Items to return (default: 30) |
| `showOnly` | `PenaltyType` | Query | No | Filter by penalty type (default: Any) |
| `ignoreAutomated` | `bool` | Query | No | Exclude automated penalties (default: true) |

**Authorization:** `Permissions.Penalty.Read`

**Penalty Types:**
- `Any`
- `Report`
- `Warning`
- `Flag`
- `Kick`
- `TempBan`
- `Ban`
- `Unban`

**Response:** `IList<PenaltyInfo>`

```json
[
  {
    "offenderInfo": {
      "clientName": "string",
      "clientId": 0,
      "ipAddress": 0,
      "networkId": 0
    },
    "punisherInfo": {
      "clientName": "string",
      "clientId": 0,
      "ipAddress": 0,
      "networkId": 0
    },
    "offense": "string",
    "dateTime": "2024-01-01T00:00:00Z",
    "timeStamp": 1704067200
  }
]
```

---

#### POST `/api/penalty/unban/{targetId}`

Unbans a client.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `targetId` | `int` | Route | Yes | Client ID to unban |

**Request Body:**
```json
{
  "reason": "string"
}
```

**Authorization:** Authenticated

**Response:**
```json
{
  "message": "string"
}
```

---

### ServerController

**Base Route:** `api/server`

#### GET `/api/server`

Retrieves all servers.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `game` | `Game?` | Query | No | Filter by game type |

**Response:** `IEnumerable<ServerInfo>`

```json
[
  {
    "name": "string",
    "port": 0,
    "map": "string",
    "gameType": "string",
    "clientCount": 0,
    "maxClients": 0,
    "privateClientSlots": 0,
    "chatHistory": [ /* ChatInfo[] */ ],
    "players": [ /* PlayerInfo[] */ ],
    "reports": [ /* Report[] */ ],
    "clientHistory": { /* ClientHistoryInfo */ },
    "id": "string",
    "online": true,
    "connectProtocolUrl": "string",
    "ipAddress": "string",
    "externalIPAddress": "string",
    "isPasswordProtected": false,
    "resolvedExternalIPAddress": "string",
    "endpoint": "127.0.0.1:28960",
    "game": "IW4"
  }
]
```

---

#### GET `/api/server/{id}`

Retrieves a specific server.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `id` | `string` | Route | Yes | Server ID |

**Response:** `ServerInfo`

---

#### GET `/api/server/{id}/scoreboard`

Retrieves server scoreboard.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `id` | `string` | Route | Yes | Server ID |

**Response:** `ScoreboardInfo`

```json
{
  "serverName": "string",
  "serverId": "string",
  "gameCode": "IW4",
  "mapName": "string",
  "orderByKey": "score",
  "shouldOrderDescending": true,
  "clientInfo": [
    {
      "clientName": "string",
      "clientId": 0,
      "score": 0,
      "ping": 0,
      "kills": 0,
      "deaths": 0,
      "scorePerMinute": 0.0,
      "kdr": 0.0,
      "zScore": 0.0,
      "team": "None"
    }
  ]
}
```

---

#### GET `/api/server/{id}/history`

Retrieves server client history.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `id` | `string` | Route | Yes | Server ID |

**Response:** `IEnumerable<ClientCountSnapshot>`

---

### StatsController

**Base Route:** `api/stats`

#### GET `/api/stats/{clientId}/advanced`

Retrieves advanced client statistics.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `clientId` | `int` | Route | Yes | Client ID |
| `serverId` | `string?` | Query | No | Filter by server |

**Response:** `AdvancedStatsInfo`

---

#### GET `/api/stats/top`

Retrieves top players.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `count` | `int` | Query | No | Number of players (default: 25) |
| `offset` | `int` | Query | No | Items to skip (default: 0) |
| `serverId` | `string?` | Query | No | Filter by server |

**Response:** `TopStatsResponse`

```json
{
  "players": [
    {
      "name": "string",
      "clientId": 0,
      "kills": 0,
      "deaths": 0,
      "kdr": 0.0,
      "rating": 0.0,
      "ranking": 1,
      "timePlayed": 0
    }
  ],
  "totalRankedClients": 0
}
```

---

#### GET `/api/stats/{clientId}`

Retrieves client statistics.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `clientId` | `int` | Route | Yes | Client ID |

**Response:** `IList<StatsInfoResult>`

---

#### GET `/api/stats/message/context`

Retrieves chat message context around a timestamp.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `serverId` | `string` | Query | Yes | Server ID |
| `when` | `long` | Query | Yes | Unix timestamp |

**Response:** `List<MessageResponse>`

---

#### GET `/api/stats/penalty/{penaltyId}/context`

Retrieves automated penalty context information.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `penaltyId` | `int` | Route | Yes | Penalty ID |

**Authorization:** `Permissions.BanManagementPage.Read`

**Response:** `List<Dictionary<string, string>>`

---

### AccountController

**Route:** `/Account`

#### POST `/Account/Login`

Authenticates via form submission.

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| `clientId` | `int` | Form | Yes | Client ID |
| `password` | `string` | Form | Yes | Password |

**Response:** Redirect on success, `401 Unauthorized` on failure

---

#### POST `/Account/Logout`

Logs out and redirects to home.

**Response:** Redirect to `/`

---

## Common Objects

### PaginationRequest

Base class for paginated requests.

| Property | Type | Description |
|----------|------|-------------|
| `offset` | `int` | Number of items to skip |
| `count` | `int` | Number of items to return (default: 50) |
| `filter` | `string` | Filter query string |
| `direction` | `SortDirection` | `Ascending` or `Descending` |
| `sortColumn` | `string` | Column to sort by |
| `before` | `DateTime?` | Filter before date |
| `after` | `DateTime?` | Filter after date |

### Game Enum

Supported game types:

| Value | Description |
|-------|-------------|
| `IW3` | Call of Duty 4: Modern Warfare |
| `IW4` | Call of Duty: Modern Warfare 2 |
| `IW5` | Call of Duty: Modern Warfare 3 |
| `IW6` | Call of Duty: Ghosts |
| `T4` | Call of Duty: World at War |
| `T5` | Call of Duty: Black Ops |
| `T6` | Call of Duty: Black Ops 2 |
| `T7` | Call of Duty: Black Ops 3 |
| `SHG1` | Call of Duty: Advanced Warfare |
| `H1` | Call of Duty 4: Remastered |
| `H2M` | H2M-Mod |

### Permission Enum

Client permission levels:

| Value | Level |
|-------|-------|
| `Banned` | -1 |
| `User` | 0 |
| `Flagged` | 1 |
| `Trusted` | 2 |
| `Moderator` | 3 |
| `Administrator` | 4 |
| `SeniorAdmin` | 5 |
| `Owner` | 6 |
| `Console` | 7 |

### MetaType Enum

Client metadata types for filtering profile data.

---

## Sensitive Data Filtering

The following fields are automatically filtered based on user permissions:

| Required Permission | Filtered Fields |
|---------------------|-----------------|
| `ClientIPAddress.Read` | `IPAddress`, `IPs`, `CurrentClientIp`, `MatchedClientIp`, `OffenderIPAddress`, `PunisherIPAddress` |
| `ClientGuid.Read` | `NetworkId`, `OffenderNetworkId`, `PunisherNetworkId` |
| `ClientLevel.Read` | `Level`, `LevelInt`, `ClientLevel`, `ClientLevelValue`, `OffenderLevel`, `PunisherLevel` (defaults to "User") |

> [!IMPORTANT]
> Sensitive fields will be omitted or masked if the requesting user lacks the appropriate permissions.

---

## Error Responses

### ErrorResponse

Standard error response format:

```json
{
  "messages": ["Error message 1", "Error message 2"]
}
```

### HTTP Status Codes

| Code | Description |
|------|-------------|
| `200` | Success |
| `204` | Success (no content) |
| `400` | Bad Request - Invalid parameters |
| `401` | Unauthorized - Authentication required |
| `403` | Forbidden - Insufficient permissions |
| `404` | Not Found - Resource does not exist |
| `500` | Internal Server Error |
