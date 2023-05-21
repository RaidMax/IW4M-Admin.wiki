# IPEndPointConverter `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.IPEndPointConverter[[IPEndPointConverter]]
  end
  subgraph Newtonsoft.Json
Newtonsoft.Json.JsonConverter[[JsonConverter]]
  end
Newtonsoft.Json.JsonConverter --> IW4MAdmin.Application.Misc.IPEndPointConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `bool` | [`CanConvert`](#canconvert)(`Type` objectType) |
| `object` | [`ReadJson`](#readjson)(`JsonReader` reader, `Type` objectType, `object` existingValue, `JsonSerializer` serializer) |
| `void` | [`WriteJson`](#writejson)(`JsonWriter` writer, `object` value, `JsonSerializer` serializer) |

## Details
### Inheritance
 - `JsonConverter`

### Constructors
#### IPEndPointConverter
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFMeta.cs#L30)
```csharp
public IPEndPointConverter()
```

### Methods
#### CanConvert
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/SerializationHelpers.cs#L34)
```csharp
public override bool CanConvert(Type objectType)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | objectType |   |

#### WriteJson
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/SerializationHelpers.cs#L39)
```csharp
public override void WriteJson(JsonWriter writer, object value, JsonSerializer serializer)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `JsonWriter` | writer |   |
| `object` | value |   |
| `JsonSerializer` | serializer |   |

#### ReadJson
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/SerializationHelpers.cs#L48)
```csharp
public override object ReadJson(JsonReader reader, Type objectType, object existingValue, JsonSerializer serializer)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `JsonReader` | reader |   |
| `Type` | objectType |   |
| `object` | existingValue |   |
| `JsonSerializer` | serializer |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
