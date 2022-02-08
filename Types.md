# Types

This is a list of all the types available on the API

- [Cvar](#Cvar)
- [Edict](#Edict)
- [ServerClient](#ServerClient)

## Cvar

### GetString

Gets the string value of this cvar

```csharp
String GetString()
```

### GetNumber

Gets the numeric value of this cvar

```csharp
Float GetNumber()
```

### GetBool

Gets the boolean value of this cvar. If value \>\= 1 then it's considered true.

```csharp
Bool GetBool()
```

## Edict

### SetField

```csharp
Void SetField(String name, String value)
```

### SetField

```csharp
Void SetField(String name, Int value)
```

### SetField

```csharp
Void SetField(String name, Vector3 value)
```

### SetField

```csharp
Void SetField(String name, Float value)
```

### SetField

```csharp
Void SetField(String name, Edict value)
```

### GetFieldString

```csharp
String GetFieldString(String name)
```

### GetFieldInt

```csharp
Int GetFieldInt(String name)
```

### GetFieldFloat

```csharp
Float GetFieldFloat(String name)
```

### GetFieldVector

```csharp
Vector3 GetFieldVector(String name)
```

### GetFieldEdict

```csharp
Edict GetFieldEdict(String name)
```

### GetFieldFunction

```csharp
QCFunction GetFieldFunction(String name)
```

### Properties

#### Index (Read\-only)

Type: `Int`

The index of this edict

#### Classname

Type: `String`

Gets or sets the classname for this edict, based on the field "classname"

#### Origin

Type: `Vector3`

Gets or sets the origin for this edict, baed on the field "origin"

## ServerClient

### Properties

#### Color (Read\-only)

Type: `Int`

#### Edict (Read\-only)

Type: `Edict`

#### Active (Read\-only)

Type: `Bool`

#### Name (Read\-only)

Type: `String`
