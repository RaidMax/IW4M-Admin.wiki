# IMasterApi `Public interface`

## Description
Defines the capabilities of the master API

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.API.Master
  IW4MAdmin.Application.API.Master.IMasterApi[[IMasterApi]]
  class IW4MAdmin.Application.API.Master.IMasterApi interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`AuthorizationToken`](#authorizationtoken) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`Response`&lt;[`ResultMessage`](./iw4madminapplicationapimaster-ResultMessage)&gt;&gt; | [`AddInstance`](#addinstance)([`ApiInstance`](./iw4madminapplicationapimaster-ApiInstance) instance) |
| `Task`&lt;[`TokenId`](./iw4madminapplicationapimaster-TokenId)&gt; | [`Authenticate`](#authenticate)([`AuthenticationId`](./iw4madminapplicationapimaster-AuthenticationId) Id) |
| `Task`&lt;`List`&lt;[`Layout`](./sharedlibrarycorelocalization-Layout)&gt;&gt; | [`GetLocalization`](#getlocalization-12)(`...`) |
| `Task`&lt;`IEnumerable`&lt;[`PluginSubscriptionContent`](./iw4madminapplicationapimaster-PluginSubscriptionContent)&gt;&gt; | [`GetPluginSubscription`](#getpluginsubscription)(`Guid` instanceId, `string` subscription_id) |
| `Task`&lt;[`VersionInfo`](./iw4madminapplicationapimaster-VersionInfo)&gt; | [`GetVersion`](#getversion)(`int` apiVersion) |
| `Task`&lt;`Response`&lt;[`ResultMessage`](./iw4madminapplicationapimaster-ResultMessage)&gt;&gt; | [`UpdateInstance`](#updateinstance)(`string` id, [`ApiInstance`](./iw4madminapplicationapimaster-ApiInstance) instance) |

## Details
### Summary
Defines the capabilities of the master API

### Methods
#### Authenticate
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L74)
```csharp
public Task<TokenId> Authenticate(AuthenticationId Id)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`AuthenticationId`](./iw4madminapplicationapimaster-AuthenticationId) | Id |   |

#### AddInstance
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L77)
```csharp
public Task<Response<ResultMessage>> AddInstance(ApiInstance instance)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ApiInstance`](./iw4madminapplicationapimaster-ApiInstance) | instance |   |

#### UpdateInstance
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L77)
```csharp
public Task<Response<ResultMessage>> UpdateInstance(string id, ApiInstance instance)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | id |   |
| [`ApiInstance`](./iw4madminapplicationapimaster-ApiInstance) | instance |   |

#### GetVersion
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L79)
```csharp
public Task<VersionInfo> GetVersion(int apiVersion)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | apiVersion |   |

#### GetLocalization [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L79)
```csharp
public Task<List<Layout>> GetLocalization()
```

#### GetLocalization [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L81)
```csharp
public Task<Layout> GetLocalization(string languageTag)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | languageTag |   |

#### GetPluginSubscription
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L81)
```csharp
public Task<IEnumerable<PluginSubscriptionContent>> GetPluginSubscription(Guid instanceId, string subscription_id)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Guid` | instanceId |   |
| `string` | subscription_id |   |

### Properties
#### AuthorizationToken
```csharp
public string AuthorizationToken { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
