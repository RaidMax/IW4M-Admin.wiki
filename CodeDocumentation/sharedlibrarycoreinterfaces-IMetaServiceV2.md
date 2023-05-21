# IMetaServiceV2 `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMetaServiceV2[[IMetaServiceV2]]
  class SharedLibraryCore.Interfaces.IMetaServiceV2 interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddRuntimeMeta`](#addruntimemeta)([`MetaType`](./sharedlibrarycoreinterfaces-MetaType) metaKey, `Func`&lt;`T`, `CancellationToken`, `Task`&lt;`IEnumerable`&lt;`TReturn`&gt;&gt;&gt; metaAction) |
| `Task` | [`DecrementPersistentMeta`](#decrementpersistentmeta)(`string` metaKey, `int` decrementAmount, `int` clientId, `CancellationToken` token)<br>decrements meta value and persists to the database if the meta value does not already exist it will be set to the decrement amount the assumption is made that the existing value is Int32 |
| `Task`&lt;[`EFMeta`](./datamodels-EFMeta)&gt; | [`GetPersistentMeta`](#getpersistentmeta-12)(`...`)<br>retrieves meta entry |
| `Task`&lt;[`EFMeta`](./datamodels-EFMeta)&gt; | [`GetPersistentMetaByLookup`](#getpersistentmetabylookup)(`string` metaKey, `string` lookupKey, `int` clientId, `CancellationToken` token)<br>retrieves meta entry by with associated lookup value as string |
| `Task`&lt;`T`&gt; | [`GetPersistentMetaValue`](#getpersistentmetavalue-12)(`...`) |
| `Task`&lt;`IEnumerable`&lt;[`IClientMeta`](./sharedlibrarycoreinterfaces-IClientMeta)&gt;&gt; | [`GetRuntimeMeta`](#getruntimemeta-12)(`...`)<br>retrieves all the runtime meta information for given client idea |
| `Task` | [`IncrementPersistentMeta`](#incrementpersistentmeta)(`string` metaKey, `int` incrementAmount, `int` clientId, `CancellationToken` token)<br>increments meta value and persists to the database if the meta value does not already exist it will be set to the increment amount the assumption is made that the existing value is Int32 |
| `Task` | [`RemovePersistentMeta`](#removepersistentmeta-12)(`...`)<br>removes meta key with given value |
| `Task` | [`SetPersistentMeta`](#setpersistentmeta-12)(`...`)<br>adds or updates meta key and value to the database as simple string |
| `Task` | [`SetPersistentMetaForLookupKey`](#setpersistentmetaforlookupkey)(`string` metaKey, `string` lookupKey, `int` lookupId, `int` clientId, `CancellationToken` token)<br>Sets meta key to a linked lookup key and id |
| `Task` | [`SetPersistentMetaValue`](#setpersistentmetavalue-12)(`...`) |

## Details
### Methods
#### SetPersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L26)
```csharp
public Task SetPersistentMeta(string metaKey, string metaValue, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `string` | metaValue | value of the meta data |
| `int` | clientId | id of the client to save the meta for |
| `CancellationToken` | token |  |

##### Summary
adds or updates meta key and value to the database as simple string

##### Returns


#### SetPersistentMetaValue [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L26)
```csharp
public Task SetPersistentMetaValue<T>(string metaKey, T metaValue, int clientId, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `T` | metaValue |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### SetPersistentMetaForLookupKey
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L27)
```csharp
public Task SetPersistentMetaForLookupKey(string metaKey, string lookupKey, int lookupId, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | Key for the client meta |
| `string` | lookupKey | Key of the global lookup meta |
| `int` | lookupId | Id in the list of lookup values |
| `int` | clientId | id of the client |
| `CancellationToken` | token |  |

##### Summary
Sets meta key to a linked lookup key and id

##### Returns


#### IncrementPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L27)
```csharp
public Task IncrementPersistentMeta(string metaKey, int incrementAmount, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `int` | incrementAmount | value to increment by |
| `int` | clientId | id of the client to save the meta for |
| `CancellationToken` | token |  |

##### Summary
increments meta value and persists to the database if the meta value does not already exist it will be set to the increment amount the assumption is made that the existing value is Int32

##### Returns


#### DecrementPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L29)
```csharp
public Task DecrementPersistentMeta(string metaKey, int decrementAmount, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `int` | decrementAmount | value to increment by |
| `int` | clientId | id of the client to save the meta for |
| `CancellationToken` | token |  |

##### Summary
decrements meta value and persists to the database if the meta value does not already exist it will be set to the decrement amount the assumption is made that the existing value is Int32

##### Returns


#### GetPersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L29)
```csharp
public Task<EFMeta> GetPersistentMeta(string metaKey, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |  |
| `int` | clientId |  |
| `CancellationToken` | token |  |

##### Summary
retrieves meta entry

##### Returns


#### GetPersistentMetaValue [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L27)
```csharp
public Task<T> GetPersistentMetaValue<T>(string metaKey, int clientId, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### GetPersistentMetaByLookup
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/ParserPatternMatcher.cs#L18)
```csharp
public Task<EFMeta> GetPersistentMetaByLookup(string metaKey, string lookupKey, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |  |
| `string` | lookupKey |  |
| `int` | clientId |  |
| `CancellationToken` | token |  |

##### Summary
retrieves meta entry by with associated lookup value as string

##### Returns


#### RemovePersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/ParserPatternMatcher.cs#L24)
```csharp
public Task RemovePersistentMeta(string metaKey, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `int` | clientId | client to delete the meta for |
| `CancellationToken` | token |  |

##### Summary
removes meta key with given value

##### Returns


#### SetPersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Zombie/ZombieRoundClientStat.cs#L10)
```csharp
public Task SetPersistentMeta(string metaKey, string metaValue, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `string` | metaValue | value of the meta data |
| `CancellationToken` | token |  |

##### Summary
adds or updates meta key and value to the database

##### Returns


#### SetPersistentMetaValue [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Configuration/ScriptPluginConfiguration.cs#L8)
```csharp
public Task SetPersistentMetaValue<T>(string metaKey, T metaValue, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `T` | metaValue |   |
| `CancellationToken` | token |   |

#### RemovePersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Configuration/ScriptPluginConfiguration.cs#L11)
```csharp
public Task RemovePersistentMeta(string metaKey, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of the meta data |
| `CancellationToken` | token |  |

##### Summary
removes meta key with given value

##### Returns


#### GetPersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Zombie/ZombieRoundClientStat.cs#L11)
```csharp
public Task<EFMeta> GetPersistentMeta(string metaKey, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key to retrieve values for |
| `CancellationToken` | token |  |

##### Summary
retrieves collection of meta for given key

##### Returns


#### GetPersistentMetaValue [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/AddClientNoteCommand.cs#L17)
```csharp
public Task<T> GetPersistentMetaValue<T>(string metaKey, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `CancellationToken` | token |   |

#### AddRuntimeMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Zombie/ZombieRoundClientStat.cs#L12)
```csharp
public void AddRuntimeMeta<T, TReturn>(MetaType metaKey, Func<T, CancellationToken, Task<IEnumerable<TReturn>>> metaAction)
where T : PaginationRequest
where TReturn : IClientMeta
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`MetaType`](./sharedlibrarycoreinterfaces-MetaType) | metaKey |   |
| `Func`&lt;`T`, `CancellationToken`, `Task`&lt;`IEnumerable`&lt;`TReturn`&gt;&gt;&gt; | metaAction |   |

#### GetRuntimeMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/FindPlayerCommand.cs#L17)
```csharp
public Task<IEnumerable<IClientMeta>> GetRuntimeMeta(ClientPaginationRequest request, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) | request | request information |
| `CancellationToken` | token |  |

##### Summary
retrieves all the runtime meta information for given client idea

##### Returns


#### GetRuntimeMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Server/EFServer.cs#L11)
```csharp
public Task<IEnumerable<T>> GetRuntimeMeta<T>(ClientPaginationRequest request, MetaType metaType, CancellationToken token)
where T : IClientMeta
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) | request |   |
| [`MetaType`](./sharedlibrarycoreinterfaces-MetaType) | metaType |   |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
