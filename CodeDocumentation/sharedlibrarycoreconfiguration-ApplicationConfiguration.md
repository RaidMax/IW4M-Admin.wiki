# ApplicationConfiguration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.ApplicationConfiguration[[ApplicationConfiguration]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IBaseConfiguration[[IBaseConfiguration]]
  class SharedLibraryCore.Interfaces.IBaseConfiguration interfaceStyle;
  end
SharedLibraryCore.Interfaces.IBaseConfiguration --> SharedLibraryCore.Configuration.ApplicationConfiguration
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`AutoMessagePeriod`](#automessageperiod) | `get, set` |
| `string``[]` | [`AutoMessages`](#automessages) | `get, set` |
| `TimeSpan``[]` | [`BanDurations`](#bandurations) | `get, set` |
| `string` | [`BroadcastCommandPrefix`](#broadcastcommandprefix) | `get, set` |
| `string` | [`CommandPrefix`](#commandprefix) | `get, set` |
| [`CommunityInformationConfiguration`](./sharedlibrarycoreconfiguration-CommunityInformationConfiguration) | [`CommunityInformation`](#communityinformation) | `get, set` |
| `string` | [`ConnectionString`](#connectionstring) | `get, set` |
| `string` | [`ContactUri`](#contacturi) | `get, set` |
| `string` | [`CustomLocale`](#customlocale) | `get, set` |
| `string` | [`CustomParserEncoding`](#customparserencoding) | `get, set` |
| `string` | [`CustomSayName`](#customsayname) | `get, set` |
| `string` | [`DatabaseProvider`](#databaseprovider) | `get, set` |
| `string``[]` | [`DisallowedClientNames`](#disallowedclientnames) | `get, set` |
| `bool` | [`EnableColorCodes`](#enablecolorcodes) | `get, set` |
| `bool` | [`EnableCustomLocale`](#enablecustomlocale) | `get, set` |
| `bool` | [`EnableCustomParserEncoding`](#enablecustomparserencoding) | `get, set` |
| `bool` | [`EnableCustomSayName`](#enablecustomsayname) | `get, set` |
| `bool` | [`EnableImplicitAccountLinking`](#enableimplicitaccountlinking) | `get, set` |
| `bool` | [`EnableMultipleOwners`](#enablemultipleowners) | `get, set` |
| `bool` | [`EnablePrivilegedUserPrivacy`](#enableprivilegeduserprivacy) | `get, set` |
| `bool` | [`EnableSocialLink`](#enablesociallink) | `get, set` |
| `bool` | [`EnableSteppedHierarchy`](#enablesteppedhierarchy) | `get, set` |
| `bool` | [`EnableWebFront`](#enablewebfront) | `get, set` |
| `bool` | [`EnableWebfrontConnectionWhitelist`](#enablewebfrontconnectionwhitelist) | `get, set` |
| `string``[]` | [`GlobalRules`](#globalrules) | `get, set` |
| `string` | [`Id`](#id) | `get, set` |
| `bool` | [`IgnoreBots`](#ignorebots) | `get, set` |
| `bool` | [`IgnoreServerConnectionLost`](#ignoreserverconnectionlost) | `get, set` |
| `string` | [`IngameAccentColorKey`](#ingameaccentcolorkey) | `get, set` |
| `string` | [`ManualWebfrontUrl`](#manualwebfronturl) | `get, set` |
| `int` | [`MapChangeDelaySeconds`](#mapchangedelayseconds) | `get, set` |
| [`MapConfiguration`](./sharedlibrarycoreconfiguration-MapConfiguration)`[]` | [`Maps`](#maps) | `get, set` |
| `Uri` | [`MasterUrl`](#masterurl) | `get, set` |
| `TimeSpan` | [`MaxClientHistoryTime`](#maxclienthistorytime) | `get, set` |
| `TimeSpan` | [`MaximumTempBanTime`](#maximumtempbantime) | `get, set` |
| `Dictionary`&lt;`string`, `Permission`&gt; | [`MinimumAlertPermissions`](#minimumalertpermissions) | `get, set` |
| `int` | [`MinimumNameLength`](#minimumnamelength) | `get, set` |
| `Dictionary`&lt;`Permission`, `string`&gt; | [`OverridePermissionLevelNames`](#overridepermissionlevelnames) | `get, set` |
| `Dictionary`&lt;`string`, `List`&lt;`string`&gt;&gt; | [`PermissionSets`](#permissionsets) | `get, set` |
| `Dictionary`&lt;`string`, `string`&gt; | [`PresetPenaltyReasons`](#presetpenaltyreasons) | `get, set` |
| [`QuickMessageConfiguration`](./sharedlibrarycoreconfiguration-QuickMessageConfiguration)`[]` | [`QuickMessages`](#quickmessages) | `get, set` |
| `int` | [`RConPollRate`](#rconpollrate) | `get, set` |
| `TimeSpan` | [`RecentAliasIpLinkTimeLimit`](#recentaliasiplinktimelimit) | `get, set` |
| `int` | [`ServerConnectionAttempts`](#serverconnectionattempts) | `get, set` |
| `TimeSpan` | [`ServerDataCollectionInterval`](#serverdatacollectioninterval) | `get, set` |
| [`ServerConfiguration`](./sharedlibrarycoreconfiguration-ServerConfiguration)`[]` | [`Servers`](#servers) | `get, set` |
| `string` | [`SocialLinkAddress`](#sociallinkaddress) | `get, set` |
| `string` | [`SocialLinkTitle`](#sociallinktitle) | `get, set` |
| `string` | [`SubscriptionId`](#subscriptionid) | `get, set` |
| `bool` | [`UseLocalTranslations`](#uselocaltranslations) | `get, set` |
| [`WebfrontConfiguration`](./sharedlibrarycoreconfiguration-WebfrontConfiguration) | [`Webfront`](#webfront) | `get, set` |
| `string` | [`WebfrontBindUrl`](#webfrontbindurl) | `get, set` |
| `string``[]` | [`WebfrontConnectionWhitelist`](#webfrontconnectionwhitelist) | `get, set` |
| `string` | [`WebfrontCustomBranding`](#webfrontcustombranding) | `get, set` |
| `string` | [`WebfrontPrimaryColor`](#webfrontprimarycolor) | `get, set` |
| `string` | [`WebfrontSecondaryColor`](#webfrontsecondarycolor) | `get, set` |
| `string` | [`WebfrontUrl`](#webfronturl) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IBaseConfiguration`](./sharedlibrarycoreinterfaces-IBaseConfiguration) | [`Generate`](#generate)() |
| `string` | [`Name`](#name)() |

## Details
### Inheritance
 - [
`IBaseConfiguration`
](./sharedlibrarycoreinterfaces-IBaseConfiguration)

### Constructors
#### ApplicationConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ApplicationConfiguration.cs#L17)
```csharp
public ApplicationConfiguration()
```

### Methods
#### Generate
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ApplicationConfiguration.cs#L212)
```csharp
public virtual IBaseConfiguration Generate()
```

#### Name
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ApplicationConfiguration.cs#L233)
```csharp
public virtual string Name()
```

### Properties
#### CommunityInformation
```csharp
public CommunityInformationConfiguration CommunityInformation { get; set; }
```

#### EnableWebFront
```csharp
public bool EnableWebFront { get; set; }
```

#### WebfrontBindUrl
```csharp
public string WebfrontBindUrl { get; set; }
```

#### ManualWebfrontUrl
```csharp
public string ManualWebfrontUrl { get; set; }
```

#### WebfrontPrimaryColor
```csharp
public string WebfrontPrimaryColor { get; set; }
```

#### WebfrontSecondaryColor
```csharp
public string WebfrontSecondaryColor { get; set; }
```

#### WebfrontCustomBranding
```csharp
public string WebfrontCustomBranding { get; set; }
```

#### Webfront
```csharp
public WebfrontConfiguration Webfront { get; set; }
```

#### EnableMultipleOwners
```csharp
public bool EnableMultipleOwners { get; set; }
```

#### EnableSteppedHierarchy
```csharp
public bool EnableSteppedHierarchy { get; set; }
```

#### UseLocalTranslations
```csharp
public bool UseLocalTranslations { get; set; }
```

#### IgnoreBots
```csharp
public bool IgnoreBots { get; set; }
```

#### EnableCustomSayName
```csharp
public bool EnableCustomSayName { get; set; }
```

#### CustomSayName
```csharp
public string CustomSayName { get; set; }
```

#### EnableSocialLink
```csharp
public bool EnableSocialLink { get; set; }
```

#### SocialLinkAddress
```csharp
public string SocialLinkAddress { get; set; }
```

#### SocialLinkTitle
```csharp
public string SocialLinkTitle { get; set; }
```

#### ContactUri
```csharp
public string ContactUri { get; set; }
```

#### EnableCustomParserEncoding
```csharp
public bool EnableCustomParserEncoding { get; set; }
```

#### CustomParserEncoding
```csharp
public string CustomParserEncoding { get; set; }
```

#### EnableWebfrontConnectionWhitelist
```csharp
public bool EnableWebfrontConnectionWhitelist { get; set; }
```

#### WebfrontConnectionWhitelist
```csharp
public string WebfrontConnectionWhitelist { get; set; }
```

#### EnableCustomLocale
```csharp
public bool EnableCustomLocale { get; set; }
```

#### CustomLocale
```csharp
public string CustomLocale { get; set; }
```

#### CommandPrefix
```csharp
public string CommandPrefix { get; set; }
```

#### BroadcastCommandPrefix
```csharp
public string BroadcastCommandPrefix { get; set; }
```

#### DatabaseProvider
```csharp
public string DatabaseProvider { get; set; }
```

#### ConnectionString
```csharp
public string ConnectionString { get; set; }
```

#### RConPollRate
```csharp
public int RConPollRate { get; set; }
```

#### MaximumTempBanTime
```csharp
public TimeSpan MaximumTempBanTime { get; set; }
```

#### EnableColorCodes
```csharp
public bool EnableColorCodes { get; set; }
```

#### IngameAccentColorKey
```csharp
public string IngameAccentColorKey { get; set; }
```

#### AutoMessagePeriod
```csharp
public int AutoMessagePeriod { get; set; }
```

#### AutoMessages
```csharp
public string AutoMessages { get; set; }
```

#### GlobalRules
```csharp
public string GlobalRules { get; set; }
```

#### DisallowedClientNames
```csharp
public string DisallowedClientNames { get; set; }
```

#### MapChangeDelaySeconds
```csharp
public int MapChangeDelaySeconds { get; set; }
```

#### BanDurations
```csharp
public TimeSpan BanDurations { get; set; }
```

#### PermissionSets
```csharp
public Dictionary<string, List<string>> PermissionSets { get; set; }
```

#### MinimumAlertPermissions
```csharp
public Dictionary<string, Permission> MinimumAlertPermissions { get; set; }
```

#### PresetPenaltyReasons
```csharp
public Dictionary<string, string> PresetPenaltyReasons { get; set; }
```

#### EnablePrivilegedUserPrivacy
```csharp
public bool EnablePrivilegedUserPrivacy { get; set; }
```

#### EnableImplicitAccountLinking
```csharp
public bool EnableImplicitAccountLinking { get; set; }
```

#### RecentAliasIpLinkTimeLimit
```csharp
public TimeSpan RecentAliasIpLinkTimeLimit { get; set; }
```

#### MaxClientHistoryTime
```csharp
public TimeSpan MaxClientHistoryTime { get; set; }
```

#### ServerDataCollectionInterval
```csharp
public TimeSpan ServerDataCollectionInterval { get; set; }
```

#### ServerConnectionAttempts
```csharp
public int ServerConnectionAttempts { get; set; }
```

#### OverridePermissionLevelNames
```csharp
public Dictionary<Permission, string> OverridePermissionLevelNames { get; set; }
```

#### Servers
```csharp
public ServerConfiguration Servers { get; set; }
```

#### MinimumNameLength
```csharp
public int MinimumNameLength { get; set; }
```

#### Id
```csharp
public string Id { get; set; }
```

#### SubscriptionId
```csharp
public string SubscriptionId { get; set; }
```

#### Maps
```csharp
public MapConfiguration Maps { get; set; }
```

#### QuickMessages
```csharp
public QuickMessageConfiguration QuickMessages { get; set; }
```

#### WebfrontUrl
```csharp
public string WebfrontUrl { get; }
```

#### IgnoreServerConnectionLost
```csharp
public bool IgnoreServerConnectionLost { get; set; }
```

#### MasterUrl
```csharp
public Uri MasterUrl { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
