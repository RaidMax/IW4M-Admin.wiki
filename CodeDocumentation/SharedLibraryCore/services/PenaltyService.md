# PenaltyService `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Services
  SharedLibraryCore.Services.PenaltyService[[PenaltyService]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IEntityService_1[[IEntityService< T >]]
  class SharedLibraryCore.Interfaces.IEntityService_1 interfaceStyle;

  end
SharedLibraryCore.Interfaces.IEntityService_1 --> SharedLibraryCore.Services.PenaltyService
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`List`&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt;&gt; | [`ActivePenaltiesByRecentIdentifiers`](#activepenaltiesbyrecentidentifiers)(`int` linkId) |
| `Task`&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt; | [`Create`](#create)([`EFPenalty`](../../data/models/EFPenalty.md) newEntity) |
| `Task` | [`CreatePenaltyIdentifier`](#createpenaltyidentifier)(`int` penaltyId, `long` networkId, `int` ipv4Address) |
| `Task`&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt; | [`Delete`](#delete)([`EFPenalty`](../../data/models/EFPenalty.md) entity) |
| `Task`&lt;`IList`&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt;&gt; | [`Find`](#find)(`Func`&lt;[`EFPenalty`](../../data/models/EFPenalty.md), `bool`&gt; expression) |
| `Task`&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt; | [`Get`](#get)(`int` entityID) |
| `Task`&lt;`List`&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt;&gt; | [`GetActivePenaltiesAsync`](#getactivepenaltiesasync)(`int` linkId, `int` currentAliasId, `long` networkId, `Game` game, `Nullable`&lt;`int`&gt; ip) |
| `Task`&lt;`List`&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt;&gt; | [`GetActivePenaltiesByIdentifier`](#getactivepenaltiesbyidentifier)(`Nullable`&lt;`int`&gt; ip, `long` networkId, `Game` game) |
| `Task`&lt;`IList`&lt;[`PenaltyInfo`](../dtos/PenaltyInfo.md)&gt;&gt; | [`GetRecentPenalties`](#getrecentpenalties)(`int` count, `int` offset, `PenaltyType` showOnly, `bool` ignoreAutomated) |
| `Task`&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt; | [`GetUnique`](#getunique)(`long` entityProperty, `object` altKey) |
| `Task` | [`RemoveActivePenalties`](#removeactivepenalties)(`int` aliasLinkId, `long` networkId, `Game` game, `Nullable`&lt;`int`&gt; ipAddress) |
| `Task`&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt; | [`Update`](#update)([`EFPenalty`](../../data/models/EFPenalty.md) entity) |

## Details
### Inheritance
 - [`IEntityService`](../interfaces/IEntityServiceT.md)&lt;[`EFPenalty`](../../data/models/EFPenalty.md)&gt;

### Constructors
#### PenaltyService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginServiceResolver.cs#L16707566)
```csharp
public PenaltyService(IDatabaseContextFactory contextFactory, ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IDatabaseContextFactory`](../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |
| [`ApplicationConfiguration`](../configuration/ApplicationConfiguration.md) | appConfig |   |

### Methods
#### Create
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginServiceResolver.cs#L28)
```csharp
public virtual async Task<EFPenalty> Create(EFPenalty newEntity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFPenalty`](../../data/models/EFPenalty.md) | newEntity |   |

#### CreatePenaltyIdentifier
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L18)
```csharp
public async Task CreatePenaltyIdentifier(int penaltyId, long networkId, int ipv4Address)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | penaltyId |   |
| `long` | networkId |   |
| `int` | ipv4Address |   |

#### Delete
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L33)
```csharp
public virtual Task<EFPenalty> Delete(EFPenalty entity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFPenalty`](../../data/models/EFPenalty.md) | entity |   |

#### Find
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L43)
```csharp
public virtual async Task<IList<EFPenalty>> Find(Func<EFPenalty, bool> expression)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;[`EFPenalty`](../../data/models/EFPenalty.md), `bool`&gt; | expression |   |

#### Get
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L69)
```csharp
public virtual Task<EFPenalty> Get(int entityID)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | entityID |   |

#### GetUnique
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L74)
```csharp
public virtual Task<EFPenalty> GetUnique(long entityProperty, object altKey)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `long` | entityProperty |   |
| `object` | altKey |   |

#### Update
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L79)
```csharp
public virtual Task<EFPenalty> Update(EFPenalty entity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFPenalty`](../../data/models/EFPenalty.md) | entity |   |

#### GetRecentPenalties
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L93)
```csharp
public async Task<IList<PenaltyInfo>> GetRecentPenalties(int count, int offset, PenaltyType showOnly, bool ignoreAutomated)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | count |   |
| `int` | offset |   |
| `PenaltyType` | showOnly |   |
| `bool` | ignoreAutomated |   |

#### GetActivePenaltiesAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L112)
```csharp
public async Task<List<EFPenalty>> GetActivePenaltiesAsync(int linkId, int currentAliasId, long networkId, Game game, Nullable<int> ip)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | linkId |   |
| `int` | currentAliasId |   |
| `long` | networkId |   |
| `Game` | game |   |
| `Nullable`&lt;`int`&gt; | ip |   |

#### GetActivePenaltiesByIdentifier
```csharp
public async Task<List<EFPenalty>> GetActivePenaltiesByIdentifier(Nullable<int> ip, long networkId, Game game)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`int`&gt; | ip |   |
| `long` | networkId |   |
| `Game` | game |   |

#### ActivePenaltiesByRecentIdentifiers
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L196)
```csharp
public async Task<List<EFPenalty>> ActivePenaltiesByRecentIdentifiers(int linkId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | linkId |   |

#### RemoveActivePenalties
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L200)
```csharp
public virtual async Task RemoveActivePenalties(int aliasLinkId, long networkId, Game game, Nullable<int> ipAddress)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | aliasLinkId |   |
| `long` | networkId |   |
| `Game` | game |   |
| `Nullable`&lt;`int`&gt; | ipAddress |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
