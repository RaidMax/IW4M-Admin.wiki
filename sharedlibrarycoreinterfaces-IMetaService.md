# IMetaService `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMetaService[[IMetaService]]
  class SharedLibraryCore.Interfaces.IMetaService interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`AddPersistentMeta`](#addpersistentmeta-12)(`...`)<br>adds or updates meta key and value to the database |
| `void` | [`AddRuntimeMeta`](#addruntimemeta)([`MetaType`](./sharedlibrarycoreinterfaces-MetaType) metaKey, `Func`&lt;`T`, `Task`&lt;`IEnumerable`&lt;`V`&gt;&gt;&gt; metaAction) |
| `Task` | [`DecrementPersistentMeta`](#decrementpersistentmeta)(`string` metaKey, `int` decrementAmount, `int` clientId)<br>decrements meta value and persists to the database if the meta value does not already exist it will be set to the decrement amount |
| `Task`&lt;[`EFMeta`](./datamodels-EFMeta)&gt; | [`GetPersistentMeta`](#getpersistentmeta-12)(`...`)<br>retrieves meta data for given client and key |
| `Task`&lt;`IEnumerable`&lt;[`IClientMeta`](./sharedlibrarycoreinterfaces-IClientMeta)&gt;&gt; | [`GetRuntimeMeta`](#getruntimemeta-12)(`...`)<br>retrieves all the runtime meta information for given client idea |
| `Task` | [`IncrementPersistentMeta`](#incrementpersistentmeta)(`string` metaKey, `int` incrementAmount, `int` clientId)<br>increments meta value and persists to the database if the meta value does not already exist it will be set to the increment amount |
| `Task` | [`RemovePersistentMeta`](#removepersistentmeta-12)(`...`)<br>removes meta key with given value |
| `Task` | [`SetPersistentMeta`](#setpersistentmeta)(`string` metaKey, `string` metaValue, `int` clientId)<br>adds or updates meta key and value to the database |

## Details
### Methods
#### AddPersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L20)
```csharp
public Task AddPersistentMeta(string metaKey, string metaValue, EFClient client, EFMeta linkedMeta)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `string` | metaValue | value of the meta data |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | client | client to save the meta for |
| [`EFMeta`](./datamodels-EFMeta) | linkedMeta |  |

##### Summary
adds or updates meta key and value to the database

##### Returns


#### SetPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L20)
```csharp
public Task SetPersistentMeta(string metaKey, string metaValue, int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `string` | metaValue | value of the meta data |
| `int` | clientId | id of the client to save the meta for |

##### Summary
adds or updates meta key and value to the database

##### Returns


#### IncrementPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L21)
```csharp
public Task IncrementPersistentMeta(string metaKey, int incrementAmount, int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `int` | incrementAmount | value to increment by |
| `int` | clientId | id of the client to save the meta for |

##### Summary
increments meta value and persists to the database if the meta value does not already exist it will be set to the increment amount

##### Returns


#### DecrementPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L21)
```csharp
public Task DecrementPersistentMeta(string metaKey, int decrementAmount, int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `int` | decrementAmount | value to increment by |
| `int` | clientId | id of the client to save the meta for |

##### Summary
decrements meta value and persists to the database if the meta value does not already exist it will be set to the decrement amount

##### Returns


#### AddPersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L22)
```csharp
public Task AddPersistentMeta(string metaKey, string metaValue)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| `string` | metaValue | value of the meta data |

##### Summary
adds or updates meta key and value to the database

##### Returns


#### RemovePersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L22)
```csharp
public Task RemovePersistentMeta(string metaKey, EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of meta data |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | client | client to delete the meta for |

##### Summary
removes meta key with given value

##### Returns


#### RemovePersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L23)
```csharp
public Task RemovePersistentMeta(string metaKey, string metaValue)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key of the meta data |
| `string` | metaValue | value of the meta data |

##### Summary
removes meta key with given value

##### Returns


#### GetPersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L23)
```csharp
public Task<EFMeta> GetPersistentMeta(string metaKey, EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key to retrieve value for |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | client | client to retrieve meta for |

##### Summary
retrieves meta data for given client and key

##### Returns


#### GetPersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L24)
```csharp
public Task<IEnumerable<EFMeta>> GetPersistentMeta(string metaKey)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey | key to retrieve values for |

##### Summary
retrieves collection of meta for given key

##### Returns


#### AddRuntimeMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L24)
```csharp
public void AddRuntimeMeta<T, V>(MetaType metaKey, Func<T, Task<IEnumerable<V>>> metaAction)
where T : PaginationRequest
where V : IClientMeta
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`MetaType`](./sharedlibrarycoreinterfaces-MetaType) | metaKey |   |
| `Func`&lt;`T`, `Task`&lt;`IEnumerable`&lt;`V`&gt;&gt;&gt; | metaAction |   |

#### GetRuntimeMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L25)
```csharp
public Task<IEnumerable<IClientMeta>> GetRuntimeMeta(ClientPaginationRequest request)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) | request | request information |

##### Summary
retrieves all the runtime meta information for given client idea

##### Returns


#### GetRuntimeMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L25)
```csharp
public Task<IEnumerable<T>> GetRuntimeMeta<T>(ClientPaginationRequest request, MetaType metaType)
where T : IClientMeta
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) | request |   |
| [`MetaType`](./sharedlibrarycoreinterfaces-MetaType) | metaType |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
