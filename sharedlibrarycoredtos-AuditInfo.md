# AuditInfo `Public class`

## Description
data transfer class for audit information

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.AuditInfo[[AuditInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Action`](#action)<br>what audit action occured | `get, set` |
| `string` | [`Data`](#data)<br>additional comment data about the audit event | `get, set` |
| `string` | [`NewValue`](#newvalue)<br>new value | `get, set` |
| `string` | [`OldValue`](#oldvalue)<br>previous value | `get, set` |
| `int` | [`OriginId`](#originid)<br>id of the origin entity | `get, set` |
| `string` | [`OriginName`](#originname)<br>name of the origin entity | `get, set` |
| `Nullable`&lt;`int`&gt; | [`TargetId`](#targetid)<br>id of the target entity | `get, set` |
| `string` | [`TargetName`](#targetname)<br>name of the target entity | `get, set` |
| `DateTime` | [`When`](#when)<br>when the audit event occured | `get, set` |

## Details
### Summary
data transfer class for audit information

### Constructors
#### AuditInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginV2.cs#L55)
```csharp
public AuditInfo()
```

### Properties
#### OriginName
```csharp
public string OriginName { get; set; }
```
##### Summary
name of the origin entity

#### OriginId
```csharp
public int OriginId { get; set; }
```
##### Summary
id of the origin entity

#### TargetName
```csharp
public string TargetName { get; set; }
```
##### Summary
name of the target entity

#### TargetId
```csharp
public Nullable<int> TargetId { get; set; }
```
##### Summary
id of the target entity

#### When
```csharp
public DateTime When { get; set; }
```
##### Summary
when the audit event occured

#### Action
```csharp
public string Action { get; set; }
```
##### Summary
what audit action occured

#### Data
```csharp
public string Data { get; set; }
```
##### Summary
additional comment data about the audit event

#### OldValue
```csharp
public string OldValue { get; set; }
```
##### Summary
previous value

#### NewValue
```csharp
public string NewValue { get; set; }
```
##### Summary
new value

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
