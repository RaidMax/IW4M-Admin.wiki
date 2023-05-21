# ClientService `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Services
  SharedLibraryCore.Services.ClientService[[ClientService]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IEntityService_1[[IEntityService< T >]]
  class SharedLibraryCore.Interfaces.IEntityService_1 interfaceStyle;

  SharedLibraryCore.Interfaces.IResourceQueryHelper_2[[IResourceQueryHelper< QueryType,ResultType >]]
  class SharedLibraryCore.Interfaces.IResourceQueryHelper_2 interfaceStyle;

  end
SharedLibraryCore.Interfaces.IEntityService_1 --> SharedLibraryCore.Services.ClientService
SharedLibraryCore.Interfaces.IResourceQueryHelper_2 --> SharedLibraryCore.Services.ClientService
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`bool`&gt; | [`CanBeAutoFlagged`](#canbeautoflagged)(`int` clientId)<br>indicates if the given clientid can be autoflagged |
| `Task`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`Create`](#create)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) entity) |
| `Task`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`Delete`](#delete)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) entity) |
| `Task`&lt;`IList`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt;&gt; | [`Find`](#find)(`Func`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient), `bool`&gt; e) |
| `Task`&lt;`IList`&lt;[`PlayerInfo`](./sharedlibrarycoredtos-PlayerInfo)&gt;&gt; | [`FindClientsByIdentifier`](#findclientsbyidentifier)(`string` identifier) |
| `Task`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`Get`](#get)(`int` entityId) |
| `Task`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`GetClientForLogin`](#getclientforlogin)(`int` clientId) |
| `Task`&lt;`string`&gt; | [`GetClientNameById`](#getclientnamebyid)(`int` clientId) |
| `Task`&lt;`int`&gt; | [`GetClientReportCount`](#getclientreportcount)(`int` clientId)<br>retrieves the number of times the given client id has been reported |
| `Task`&lt;`int`&gt; | [`GetOwnerCount`](#getownercount)()<br>retrieves the number of owners<br>                (client level is owner) |
| `Task`&lt;`IList`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt;&gt; | [`GetOwners`](#getowners)() |
| `Task`&lt;`List`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt;&gt; | [`GetPrivilegedClients`](#getprivilegedclients)(`bool` includeName) |
| `Task`&lt;`int`&gt; | [`GetRecentClientCount`](#getrecentclientcount)()<br>Returns the number of clients seen today |
| `Task`&lt;`IList`&lt;[`PlayerInfo`](./sharedlibrarycoredtos-PlayerInfo)&gt;&gt; | [`GetRecentClients`](#getrecentclients)([`PaginationRequest`](./sharedlibrarycoredtos-PaginationRequest) request)<br>gets the 10 most recently added clients to IW4MAdmin |
| `Task`&lt;`int`&gt; | [`GetTotalClientsAsync`](#gettotalclientsasync)() |
| `Task`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`GetUnique`](#getunique)(`long` entityAttribute, `object` altKey) |
| `Task`&lt;`bool`&gt; | [`HasOwnerAsync`](#hasownerasync)(`CancellationToken` token) |
| `Task`&lt;[`ResourceQueryHelperResult`](./sharedlibrarycorehelpers-ResourceQueryHelperResultT)&lt;[`FindClientResult`](./sharedlibrarycoredtos-FindClientResult)&gt;&gt; | [`QueryResource`](#queryresource)([`FindClientRequest`](./sharedlibrarycoredtos-FindClientRequest) query)<br>find clients matching the given query |
| `Task` | [`UnlinkClient`](#unlinkclient)(`int` clientId)<br>Unlinks shared GUID account into its own separate account |
| `Task`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`Update`](#update)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) temporalClient) |
| `Task` | [`UpdateAlias`](#updatealias)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) temporalClient) |
| `Task` | [`UpdateLevel`](#updatelevel)(`Permission` newPermission, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) temporalClient, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) origin) |

## Details
### Inheritance
 - [`IEntityService`](./sharedlibrarycoreinterfaces-IEntityServiceT)&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt;
 - [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`FindClientRequest`](./sharedlibrarycoredtos-FindClientRequest), [`FindClientResult`](./sharedlibrarycoredtos-FindClientResult)&gt;

### Constructors
#### ClientService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L401)
```csharp
public ClientService(ILogger<ClientService> logger, IDatabaseContextFactory databaseContextFactory, ApplicationConfiguration appConfig, IGeoLocationService geoLocationService)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ClientService`](sharedlibrarycoreservices-ClientService)&gt; | logger |   |
| [`IDatabaseContextFactory`](./dataabstractions-IDatabaseContextFactory) | databaseContextFactory |   |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | appConfig |   |
| [`IGeoLocationService`](./sharedlibrarycoreinterfaces-IGeoLocationService) | geoLocationService |   |

### Methods
#### Create
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L518)
```csharp
public virtual async Task<EFClient> Create(EFClient entity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | entity |   |

#### Delete
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L314)
```csharp
public virtual Task<EFClient> Delete(EFClient entity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | entity |   |

#### Find
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L556)
```csharp
public virtual Task<IList<EFClient>> Find(Func<EFClient, bool> e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient), `bool`&gt; | e |   |

#### Get
```csharp
public virtual async Task<EFClient> Get(int entityId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | entityId |   |

#### GetUnique
```csharp
public virtual async Task<EFClient> GetUnique(long entityAttribute, object altKey)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `long` | entityAttribute |   |
| `object` | altKey |   |

#### Update
```csharp
public virtual async Task<EFClient> Update(EFClient temporalClient)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | temporalClient |   |

#### QueryResource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L23)
```csharp
public virtual async Task<ResourceQueryHelperResult<FindClientResult>> QueryResource(FindClientRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`FindClientRequest`](./sharedlibrarycoredtos-FindClientRequest) | query | query filters |

##### Summary
find clients matching the given query

##### Returns


#### UpdateLevel
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L80)
```csharp
public virtual async Task UpdateLevel(Permission newPermission, EFClient temporalClient, EFClient origin)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Permission` | newPermission |   |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | temporalClient |   |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | origin |   |

#### UpdateAlias
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L83)
```csharp
public async Task UpdateAlias(EFClient temporalClient)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | temporalClient |   |

#### GetClientReportCount
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L119)
```csharp
public async Task<int> GetClientReportCount(int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | clientId | client id to search for report counts of |

##### Summary
retrieves the number of times the given client id has been reported

##### Returns


#### CanBeAutoFlagged
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L124)
```csharp
public async Task<bool> CanBeAutoFlagged(int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | clientId |  |

##### Summary
indicates if the given clientid can be autoflagged

##### Returns


#### UnlinkClient
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginFactory.cs#L13)
```csharp
public async Task UnlinkClient(int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | clientId |  |

##### Summary
Unlinks shared GUID account into its own separate account

##### Returns


#### GetOwners
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginFactory.cs#L19)
```csharp
public async Task<IList<EFClient>> GetOwners()
```

#### HasOwnerAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L17)
```csharp
public async Task<bool> HasOwnerAsync(CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | token |   |

#### GetOwnerCount
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L27)
```csharp
public virtual async Task<int> GetOwnerCount()
```
##### Summary
retrieves the number of owners
                (client level is owner)

##### Returns


#### GetClientForLogin
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L32)
```csharp
public async Task<EFClient> GetClientForLogin(int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | clientId |   |

#### GetPrivilegedClients
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L38)
```csharp
public async Task<List<EFClient>> GetPrivilegedClients(bool includeName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `bool` | includeName |   |

#### FindClientsByIdentifier
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L16707566)
```csharp
public async Task<IList<PlayerInfo>> FindClientsByIdentifier(string identifier)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | identifier |   |

#### GetTotalClientsAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L16707566)
```csharp
public async Task<int> GetTotalClientsAsync()
```

#### GetRecentClientCount
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L80)
```csharp
public async Task<int> GetRecentClientCount()
```
##### Summary
Returns the number of clients seen today

##### Returns


#### GetRecentClients
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginServiceResolver.cs#L14)
```csharp
public async Task<IList<PlayerInfo>> GetRecentClients(PaginationRequest request)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`PaginationRequest`](./sharedlibrarycoredtos-PaginationRequest) | request |   |

##### Summary
gets the 10 most recently added clients to IW4MAdmin

##### Returns


#### GetClientNameById
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginServiceResolver.cs#L20)
```csharp
public async Task<string> GetClientNameById(int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | clientId |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
