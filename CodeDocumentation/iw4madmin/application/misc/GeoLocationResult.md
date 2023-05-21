# GeoLocationResult `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.GeoLocationResult[[GeoLocationResult]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGeoLocationResult[[IGeoLocationResult]]
  class SharedLibraryCore.Interfaces.IGeoLocationResult interfaceStyle;
  end
SharedLibraryCore.Interfaces.IGeoLocationResult --> IW4MAdmin.Application.Misc.GeoLocationResult
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ASN`](#asn) | `get, set` |
| `string` | [`Country`](#country) | `get, set` |
| `string` | [`CountryCode`](#countrycode) | `get, set` |
| `string` | [`Organization`](#organization) | `get, set` |
| `string` | [`Region`](#region) | `get, set` |
| `string` | [`Timezone`](#timezone) | `get, set` |

## Details
### Inheritance
 - [
`IGeoLocationResult`
](../../../sharedlibrarycore/interfaces/IGeoLocationResult.md)

### Constructors
#### GeoLocationResult
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L246)
```csharp
public GeoLocationResult()
```

### Properties
#### Country
```csharp
public virtual string Country { get; set; }
```

#### CountryCode
```csharp
public virtual string CountryCode { get; set; }
```

#### Region
```csharp
public virtual string Region { get; set; }
```

#### ASN
```csharp
public virtual string ASN { get; set; }
```

#### Timezone
```csharp
public virtual string Timezone { get; set; }
```

#### Organization
```csharp
public virtual string Organization { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
