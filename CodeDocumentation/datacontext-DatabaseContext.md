# DatabaseContext `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Context
  Data.Context.DatabaseContext[[DatabaseContext]]
  class Data.Context.DatabaseContext abstractStyle;
  end
  subgraph Microsoft.EntityFrameworkCore
Microsoft.EntityFrameworkCore.DbContext[[DbContext]]
  end
Microsoft.EntityFrameworkCore.DbContext --> Data.Context.DatabaseContext
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `DbSet`&lt;[`EFACSnapshot`](./datamodelsclientstats-EFACSnapshot)&gt; | [`ACSnapshots`](#acsnapshots) | `get, set` |
| `DbSet`&lt;[`EFAliasLink`](./datamodels-EFAliasLink)&gt; | [`AliasLinks`](#aliaslinks) | `get, set` |
| `DbSet`&lt;[`EFAlias`](./datamodels-EFAlias)&gt; | [`Aliases`](#aliases) | `get, set` |
| `DbSet`&lt;[`EFClientKill`](./datamodelsclient-EFClientKill)&gt; | [`ClientKills`](#clientkills) | `get, set` |
| `DbSet`&lt;[`EFClientMessage`](./datamodelsclient-EFClientMessage)&gt; | [`ClientMessages`](#clientmessages) | `get, set` |
| `DbSet`&lt;[`EFClientStatistics`](./datamodelsclientstats-EFClientStatistics)&gt; | [`ClientStatistics`](#clientstatistics) | `get, set` |
| `DbSet`&lt;[`EFClient`](./datamodelsclient-EFClient)&gt; | [`Clients`](#clients) | `get, set` |
| `DbSet`&lt;[`EFClientConnectionHistory`](./datamodelsclient-EFClientConnectionHistory)&gt; | [`ConnectionHistory`](#connectionhistory) | `get, set` |
| `DbSet`&lt;[`EFChangeHistory`](./datamodels-EFChangeHistory)&gt; | [`EFChangeHistory`](#efchangehistory) | `get, set` |
| `DbSet`&lt;[`EFMeta`](./datamodels-EFMeta)&gt; | [`EFMeta`](#efmeta) | `get, set` |
| `DbSet`&lt;[`EFHitLocation`](./datamodelsclientstatsreference-EFHitLocation)&gt; | [`HitLocations`](#hitlocations) | `get, set` |
| `DbSet`&lt;[`EFClientHitStatistic`](./datamodelsclientstats-EFClientHitStatistic)&gt; | [`HitStatistics`](#hitstatistics) | `get, set` |
| `DbSet`&lt;[`EFInboxMessage`](./datamodelsmisc-EFInboxMessage)&gt; | [`InboxMessages`](#inboxmessages) | `get, set` |
| `DbSet`&lt;[`EFMap`](./datamodelsclientstatsreference-EFMap)&gt; | [`Maps`](#maps) | `get, set` |
| `DbSet`&lt;[`EFPenalty`](./datamodels-EFPenalty)&gt; | [`Penalties`](#penalties) | `get, set` |
| `DbSet`&lt;[`EFPenaltyIdentifier`](./datamodels-EFPenaltyIdentifier)&gt; | [`PenaltyIdentifiers`](#penaltyidentifiers) | `get, set` |
| `DbSet`&lt;[`EFServerSnapshot`](./datamodelsserver-EFServerSnapshot)&gt; | [`ServerSnapshots`](#serversnapshots) | `get, set` |
| `DbSet`&lt;[`EFServerStatistics`](./datamodelsserver-EFServerStatistics)&gt; | [`ServerStatistics`](#serverstatistics) | `get, set` |
| `DbSet`&lt;[`EFServer`](./datamodelsserver-EFServer)&gt; | [`Servers`](#servers) | `get, set` |
| `DbSet`&lt;[`EFACSnapshotVector3`](./datamodelsclient-EFACSnapshotVector3)&gt; | [`SnapshotVector3s`](#snapshotvector3s) | `get, set` |
| `DbSet`&lt;[`Vector3`](./datamodels-Vector3)&gt; | [`Vector3s`](#vector3s) | `get, set` |
| `DbSet`&lt;[`EFWeaponAttachment`](./datamodelsclientstatsreference-EFWeaponAttachment)&gt; | [`WeaponAttachments`](#weaponattachments) | `get, set` |
| `DbSet`&lt;[`EFWeapon`](./datamodelsclientstatsreference-EFWeapon)&gt; | [`Weapons`](#weapons) | `get, set` |
| `DbSet`&lt;[`ZombieAggregateClientStat`](./datamodelszombie-ZombieAggregateClientStat)&gt; | [`ZombieClientStatAggregates`](#zombieclientstataggregates) | `get, set` |
| `DbSet`&lt;[`ZombieClientStatRecord`](./datamodelszombie-ZombieClientStatRecord)&gt; | [`ZombieClientStatRecords`](#zombieclientstatrecords) | `get, set` |
| `DbSet`&lt;[`ZombieMatchClientStat`](./datamodelszombie-ZombieMatchClientStat)&gt; | [`ZombieMatchClientStats`](#zombiematchclientstats) | `get, set` |
| `DbSet`&lt;[`ZombieMatch`](./datamodelszombie-ZombieMatch)&gt; | [`ZombieMatches`](#zombiematches) | `get, set` |
| `DbSet`&lt;[`ZombieRoundClientStat`](./datamodelszombie-ZombieRoundClientStat)&gt; | [`ZombieRoundClientStats`](#zombieroundclientstats) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `int` | [`SaveChanges`](#savechanges)() |
| `Task`&lt;`int`&gt; | [`SaveChangesAsync`](#savechangesasync)(`bool` acceptAllChangesOnSuccess, `CancellationToken` cancellationToken) |

#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`OnModelCreating`](#onmodelcreating)(`ModelBuilder` modelBuilder) |

## Details
### Inheritance
 - `DbContext`

### Constructors
#### DatabaseContext [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Services/ClientService.cs#L16707566)
```csharp
public DatabaseContext()
```

#### DatabaseContext [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Context/DatabaseContext.cs#L76)
```csharp
protected DatabaseContext(DbContextOptions options)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DbContextOptions` | options |   |

### Methods
#### SaveChangesAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Context/DatabaseContext.cs#L82)
```csharp
public override Task<int> SaveChangesAsync(bool acceptAllChangesOnSuccess, CancellationToken cancellationToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `bool` | acceptAllChangesOnSuccess |   |
| `CancellationToken` | cancellationToken |   |

#### SaveChanges
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Services/ClientService.cs#L16707566)
```csharp
public override int SaveChanges()
```

#### OnModelCreating
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Context/DatabaseContext.cs#L94)
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ModelBuilder` | modelBuilder |   |

### Properties
#### Clients
```csharp
public DbSet<EFClient> Clients { get; set; }
```

#### Aliases
```csharp
public DbSet<EFAlias> Aliases { get; set; }
```

#### AliasLinks
```csharp
public DbSet<EFAliasLink> AliasLinks { get; set; }
```

#### Penalties
```csharp
public DbSet<EFPenalty> Penalties { get; set; }
```

#### PenaltyIdentifiers
```csharp
public DbSet<EFPenaltyIdentifier> PenaltyIdentifiers { get; set; }
```

#### EFMeta
```csharp
public DbSet<EFMeta> EFMeta { get; set; }
```

#### EFChangeHistory
```csharp
public DbSet<EFChangeHistory> EFChangeHistory { get; set; }
```

#### Vector3s
```csharp
public DbSet<Vector3> Vector3s { get; set; }
```

#### SnapshotVector3s
```csharp
public DbSet<EFACSnapshotVector3> SnapshotVector3s { get; set; }
```

#### ACSnapshots
```csharp
public DbSet<EFACSnapshot> ACSnapshots { get; set; }
```

#### Servers
```csharp
public DbSet<EFServer> Servers { get; set; }
```

#### ClientKills
```csharp
public DbSet<EFClientKill> ClientKills { get; set; }
```

#### ClientMessages
```csharp
public DbSet<EFClientMessage> ClientMessages { get; set; }
```

#### ServerStatistics
```csharp
public DbSet<EFServerStatistics> ServerStatistics { get; set; }
```

#### ClientStatistics
```csharp
public DbSet<EFClientStatistics> ClientStatistics { get; set; }
```

#### HitLocations
```csharp
public DbSet<EFHitLocation> HitLocations { get; set; }
```

#### HitStatistics
```csharp
public DbSet<EFClientHitStatistic> HitStatistics { get; set; }
```

#### Weapons
```csharp
public DbSet<EFWeapon> Weapons { get; set; }
```

#### WeaponAttachments
```csharp
public DbSet<EFWeaponAttachment> WeaponAttachments { get; set; }
```

#### Maps
```csharp
public DbSet<EFMap> Maps { get; set; }
```

#### InboxMessages
```csharp
public DbSet<EFInboxMessage> InboxMessages { get; set; }
```

#### ServerSnapshots
```csharp
public DbSet<EFServerSnapshot> ServerSnapshots { get; set; }
```

#### ConnectionHistory
```csharp
public DbSet<EFClientConnectionHistory> ConnectionHistory { get; set; }
```

#### ZombieMatches
```csharp
public DbSet<ZombieMatch> ZombieMatches { get; set; }
```

#### ZombieMatchClientStats
```csharp
public DbSet<ZombieMatchClientStat> ZombieMatchClientStats { get; set; }
```

#### ZombieRoundClientStats
```csharp
public DbSet<ZombieRoundClientStat> ZombieRoundClientStats { get; set; }
```

#### ZombieClientStatAggregates
```csharp
public DbSet<ZombieAggregateClientStat> ZombieClientStatAggregates { get; set; }
```

#### ZombieClientStatRecords
```csharp
public DbSet<ZombieClientStatRecord> ZombieClientStatRecords { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
