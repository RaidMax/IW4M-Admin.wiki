# ScriptPluginWebRequest `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script
  IW4MAdmin.Application.Plugin.Script.ScriptPluginWebRequest[[ScriptPluginWebRequest]]
  end
  subgraph System
System.IEquatable_1[[IEquatable]]
  end
System.IEquatable_1 --> IW4MAdmin.Application.Plugin.Script.ScriptPluginWebRequest
```

## Members
### Properties
#### Protected  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Type` | [`EqualityContract`](#equalitycontract) | `get` |

#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `object` | [`Body`](#body) | `get, init` |
| `string` | [`ContentType`](#contenttype) | `get, init` |
| `Dictionary`&lt;`string`, `string`&gt; | [`Headers`](#headers) | `get, init` |
| `string` | [`Method`](#method) | `get, init` |
| `string` | [`Url`](#url) | `get, init` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) | [`<Clone>$`](#clone)() |
| `void` | [`Deconstruct`](#deconstruct)(out `string` Url, out `object` Body, out `string` Method, out `string` ContentType, out `Dictionary`&lt;`string`, `string`&gt; Headers) |
| `bool` | [`Equals`](#equals-12)(`...`) |
| `int` | [`GetHashCode`](#gethashcode)() |
| `string` | [`ToString`](#tostring)() |

#### Protected  methods
| Returns | Name |
| --- | --- |
| `bool` | [`PrintMembers`](#printmembers)(`StringBuilder` builder) |

#### Public Static methods
| Returns | Name |
| --- | --- |
| `bool` | `operator` [`!=`](#operator-)([`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) left, [`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) right) |
| `bool` | `operator` [`==`](#operator-)([`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) left, [`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) right) |

## Details
### Inheritance
 - `IEquatable`&lt;[`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md)&gt;

### Constructors
#### ScriptPluginWebRequest [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginWebRequest.cs#L5)
```csharp
public ScriptPluginWebRequest(string Url, object Body, string Method, string ContentType, Dictionary<string, string> Headers)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | Url |   |
| `object` | Body |   |
| `string` | Method |   |
| `string` | ContentType |   |
| `Dictionary`&lt;`string`, `string`&gt; | Headers |   |

#### ScriptPluginWebRequest [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L88)
```csharp
protected ScriptPluginWebRequest(ScriptPluginWebRequest original)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) | original |   |

### Methods
#### ToString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L65)
```csharp
public override string ToString()
```

#### PrintMembers
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L67)
```csharp
protected virtual bool PrintMembers(StringBuilder builder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `StringBuilder` | builder |   |

#### Operator !=
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L75)
```csharp
public static bool operator !=(ScriptPluginWebRequest left, ScriptPluginWebRequest right)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) | left |   |
| [`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) | right |   |

#### Operator ==
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L80)
```csharp
public static bool operator ==(ScriptPluginWebRequest left, ScriptPluginWebRequest right)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) | left |   |
| [`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) | right |   |

#### GetHashCode
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L81)
```csharp
public override int GetHashCode()
```

#### Equals [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L84)
```csharp
public override bool Equals(object obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | obj |   |

#### Equals [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L86)
```csharp
public virtual bool Equals(ScriptPluginWebRequest other)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ScriptPluginWebRequest`](iw4madmin/application/plugin/script/ScriptPluginWebRequest.md) | other |   |

#### <Clone>$
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L88)
```csharp
public virtual ScriptPluginWebRequest <Clone>$()
```

#### Deconstruct
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L90)
```csharp
public void Deconstruct(out string Url, out object Body, out string Method, out string ContentType, out Dictionary<string, string> Headers)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `out` `string` | Url |   |
| `out` `object` | Body |   |
| `out` `string` | Method |   |
| `out` `string` | ContentType |   |
| `out` `Dictionary`&lt;`string`, `string`&gt; | Headers |   |

### Properties
#### EqualityContract
```csharp
protected virtual Type EqualityContract { get; }
```

#### Url
```csharp
public string Url { get; init; }
```

#### Body
```csharp
public object Body { get; init; }
```

#### Method
```csharp
public string Method { get; init; }
```

#### ContentType
```csharp
public string ContentType { get; init; }
```

#### Headers
```csharp
public Dictionary<string, string> Headers { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
