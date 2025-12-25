# API Endpoints
---

## AdminController
**Base Route:** `api/admin`  
**Controller Authorization:** `[Authorize]` (authenticated users)

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `GET` | `/audit` | `PaginationRequest` (query) | `IList<AuditInfo>` | `Permissions.AuditPage.Read` |
| `GET` | `/bans` | `BanInfoRequest` (query) | `ResourceQueryHelperResult<BanInfo>` | `Permissions.BanManagementPage.Read` |
| `GET` | `/alerts` | - | `IEnumerable<AlertState>` | Authenticated |
| `POST` | `/alerts/{id:guid}/dismiss` | `id` (route, Guid) | - | Authenticated |
| `POST` | `/alerts/dismiss/all` | - | - | Authenticated |
| `GET` | `/reports` | - | `IEnumerable<ServerReportsInfo>` | Authenticated |

---

## ClientController
**Base Route:** `api/client`  
**Controller Authorization:** None (per-endpoint)

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `GET` | `/search` | `ClientResourceRequest` (query) | `IEnumerable<ClientResourceResponse>` | None |
| `GET` | `/privileged` | - | `Dictionary<Permission, IList<ClientInfo>>` | `Permissions.PrivilegedClientsPage.Read` |
| `GET` | `/{clientId:int}` | `clientId` (route, int) | `ClientInfoResult` | None |
| `GET` | `/{clientId:int}/profile` | `clientId` (route), `metaFilterType` (query, MetaType?) | `PlayerInfo` | None |
| `GET` | `/{clientId:int}/meta` | `clientId` (route), `count`, `offset`, `startAt`, `metaType` (query) | `IEnumerable<BaseMetaResponse>` | None |
| `POST` | `/{clientId:int}/login` | `clientId` (route), `PasswordRequest` (body) | - | None |
| `POST` | `/logout` | - | - | None |

### ClientResourceRequest Parameters
- `ClientName` (string?), `IsExactClientName` (bool)
- `ClientIp` (string?), `IsExactClientIp` (bool)
- `ClientGuid` (string?)
- `ClientLevel` (EFClient.Permission?)
- `GameName` (Reference.Game?)
- `ClientConnected` (DateTime?)
- `Direction` (SortDirection?)
- `SortColumn` (string?)
- `Offset` (int), `Count` (int)

---

## ConfigurationController
**Base Route:** `api/configuration`  
**Controller Authorization:** `[Authorize(Roles = "Owner")]`

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `GET` | `/files` | - | `IEnumerable<ConfigurationFileInfo>` | Owner role |
| `POST` | `/files/{fileName}` | `fileName` (route), `ConfigurationFileInfo` (body) | - | Owner role |

---

## ConsoleController
**Base Route:** `api/console`  
**Controller Authorization:** None (per-endpoint)

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `POST` | `/execute` | `CommandRequest` (body: `ServerId`, `Command`) | `IEnumerable<CommandResponseInfo>` | `Permissions.ConsolePage.Read` |

---

## InformationController
**Base Route:** `api/information`  
**Controller Authorization:** None

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `GET` | `/about` | - | `AboutInfo` | None |
| `GET` | `/help` | - | `List<CommandGroupInfo>` | None |
| `GET` | `/stats` | - | `SystemInfo` | None |

---

## InteractionController
**Base Route:** `api/interaction`  
**Controller Authorization:** None

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `GET` | `/{interactionName}` | `interactionName` (route), query params (dynamic) | `InteractionResponse` | None (interaction-specific) |

---

## NavigationController
**Base Route:** `api/navigation`  
**Controller Authorization:** None

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `GET` | `/` | - | `NavigationInfo` | None |

---

## PenaltyController
**Base Route:** `api/penalty`  
**Controller Authorization:** None (per-endpoint)

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `GET` | `/` | `offset`, `count`, `showOnly` (PenaltyType), `ignoreAutomated` (query) | `IList<PenaltyInfo>` | `Permissions.Penalty.Read` |
| `POST` | `/unban/{targetId:int}` | `targetId` (route), `UnbanRequest` (body: `Reason`) | `{ message }` | Authenticated |

---

## ServerController
**Base Route:** `api/server`  
**Controller Authorization:** None

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `GET` | `/` | `game` (query, Reference.Game?) | `IEnumerable<ServerInfo>` | None |
| `GET` | `/{id}` | `id` (route, string) | `ServerInfo` | None |
| `GET` | `/{id}/scoreboard` | `id` (route, string) | `ScoreboardInfo` | None |
| `GET` | `/{id}/history` | `id` (route, string) | `IEnumerable<ClientCountSnapshot>` | None |

---

## StatsController
**Base Route:** `api/stats`  
**Controller Authorization:** None (per-endpoint)

| Method | Route | Parameters | Return Type | Authorization |
|--------|-------|------------|-------------|---------------|
| `GET` | `/{clientId:int}/advanced` | `clientId` (route), `serverId` (query, string?) | `AdvancedStatsInfo` | None |
| `GET` | `/top` | `count`, `offset`, `serverId` (query) | `TopStatsResponse` | None |
| `GET` | `/{clientId:int}` | `clientId` (route) | `IList<StatsInfoResult>` | None |
| `GET` | `/message/context` | `serverId`, `when` (query) | `List<MessageResponse>` | None |
| `GET` | `/penalty/{penaltyId:int}/context` | `penaltyId` (route) | `List<Dictionary<string, string>>` | `Permissions.BanManagementPage.Read` |

---

## Authorization Policies Summary

| Policy | Required Permission |
|--------|---------------------|
| `Permissions.AuditPage.Read` | View audit logs |
| `Permissions.BanManagementPage.Read` | View ban management |
| `Permissions.PrivilegedClientsPage.Read` | View privileged clients list |
| `Permissions.ConsolePage.Read` | Execute console commands |
| `Permissions.Penalty.Read` | View penalties |
| `Owner` role | Configuration management |

---

## Sensitive Data Filtering

The following fields are automatically filtered based on user permissions:

| Permission | Filtered Fields |
|------------|-----------------|
| `ClientIPAddress.Read` | `IPAddress`, `IPs`, `CurrentClientIp`, `MatchedClientIp`, `OffenderIPAddress`, `PunisherIPAddress` |
| `ClientGuid.Read` | `NetworkId`, `OffenderNetworkId`, `PunisherNetworkId` |
| `ClientLevel.Read` | `Level`, `LevelInt`, `ClientLevel`, `ClientLevelValue`, `OffenderLevel`, `PunisherLevel` (defaults to "User") |
