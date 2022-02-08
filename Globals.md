# Globals

This is a list of all the globals available on the API

- [Builtins](#Builtins)
- [Console](#Console)
- [Cvars](#Cvars)
- [Debug](#Debug)
- [Game](#Game)
- [Hooks](#Hooks)
- [QC](#QC)
- [QCFunction](#QCFunction)
- [Server](#Server)
- [Timers](#Timers)

## Builtins

### ByIndexVector

Calls an engine builtin by index that returns a vector.

```csharp
Vector3 ByIndexVector(Int index, Object[] arguments)
```

### ByIndexEdict

Calls an engine builtin by index that returns an edict.

```csharp
Edict ByIndexEdict(Int index, Object[] arguments)
```

### ByIndexInt

Calls an engine builtin by index that returns an int.

```csharp
Int ByIndexInt(Int index, Object[] arguments)
```

### ByIndexBool

Calls an engine builtin by index that returns a bool.

```csharp
Bool ByIndexBool(Int index, Object[] arguments)
```

### Makevectors

Calls 'makevectors' engine builtin \#1.

```csharp
Void Makevectors(Vector3 vector)
```

### SetOrigin

Calls 'setorigin' engine builtin \#2

```csharp
Void SetOrigin(Edict entity, Vector3 origin)
```

### SetModel

Calls 'setmodel' engine builtin \#3

```csharp
Void SetModel(Edict entity, String model)
```

### SetSize

Calls 'setsize' engine builtin \#4

```csharp
Void SetSize(Edict entity, Vector3 mins, Vector3 maxs)
```

### Break

Calls 'break' engine builtin \#6

```csharp
Void Break()
```

### Random

Calls 'random' engine builtin \#7

```csharp
Float Random()
```

### Sound

Calls 'sound' engine builtin \#8

```csharp
Void Sound(Edict entity, Float channel, String snd, Float volume, Float attenuation)
```

### Normalize

Calls 'normalize' engine builtin \#9

```csharp
Vector3 Normalize(Vector3 vector)
```

### Error

Calls 'error' engine builtin \#10

```csharp
Void Error(String text)
```

### ObjError

Calls 'objerror' engine builtin \#11

```csharp
Void ObjError(String text)
```

### VLen

Calls 'vlen' engine builtin \#12

```csharp
Float VLen(Vector3 vector)
```

### VecToYaw

Calls 'vectoyaw' engine builtin \#13

```csharp
Float VecToYaw(Vector3 vector)
```

### Spawn

Calls 'spawn' engine builtin \#14

```csharp
Edict Spawn()
```

### Remove

Calls 'remove' engine builtin \#15

```csharp
Void Remove(Edict entity)
```

### TraceLine

Calls 'traceline' engine builtin \#16

```csharp
Void TraceLine(Vector3 v1, Vector3 v2, Float nomonsters, Edict forent)
```

### CheckClient

Calls 'checkclient' engine builtin \#17

```csharp
Edict CheckClient()
```

### PrecacheSound

Calls 'precache\_sound' engine builtin \#19

```csharp
String PrecacheSound(String snd)
```

### PrecacheModel

Calls 'precache\_model' engine builtin \#20

```csharp
String PrecacheModel(String model)
```

### Stuffcmd

Calls 'stuffcmd' engine builtin \#21

```csharp
Void Stuffcmd(Edict entity, String command)
```

### FindRadius

Calls 'findradius' engine builtin \#22

```csharp
Edict FindRadius(Vector3 origin, Float radius)
```

### BPrint

Calls 'bprint' engine builtin \#23

```csharp
Void BPrint(String text)
```

### SPrint

Calls 'sprint' engine builtin \#24

```csharp
Void SPrint(Edict edict, String text)
```

### DPrint

Calls 'dprint' engine builtin \#25

```csharp
Void DPrint(String text)
```

### Ftos

Calls 'ftos' engine builtin \#26.

```csharp
String Ftos(Float f)
```

### Vtos

Calls 'vtos' engine builtin \#27

```csharp
String Vtos(Float f)
```

### Coredump

Calls 'coredump' engine builtin \#28

```csharp
Void Coredump()
```

### TraceOn

Calls 'traceon' engine builtin \#29

```csharp
Void TraceOn()
```

### TraceOff

Calls 'traceoff' engine builtin \#30

```csharp
Void TraceOff()
```

### EPrint

Calls 'eprint' engine builtin \#31

```csharp
Void EPrint(Edict e)
```

### WalkMove

Calls 'walkmove' engine builtin \#32

```csharp
Float WalkMove(Float yaw, Float dist)
```

### DropToFloor

Calls 'droptofloor' engine builtin \#34

```csharp
Float DropToFloor()
```

### Lightstyle

Calls 'lightstyle' engine builtin \#35

```csharp
Void Lightstyle(Float style, String value)
```

### RInt

Calls 'rint' engine builtin \#36

```csharp
Float RInt(Float v)
```

### Floor

Calls 'floor' engine builtin \#37

```csharp
Float Floor(Float v)
```

### Ceil

Calls 'ceil' engine builtin \#38

```csharp
Float Ceil(Float v)
```

### CheckBottom

Calls 'checkbottom' engine builtin \#40

```csharp
Float CheckBottom(Edict e)
```

### PointContents

Calls 'pointcontents' engine builtin \#41

```csharp
Float PointContents(Vector3 v)
```

### FAbs

Calls 'fabs' engine builtin \#43

```csharp
Float FAbs(Float f)
```

### Aim

Calls 'aim' engine builtin \#44

```csharp
Vector3 Aim(Edict e, Float speed)
```

### Cvar

Calls 'cvar' engine builtin \#45

```csharp
Float Cvar(String s)
```

### Localcmd

Calls 'localcmd' engine builtin \#46

```csharp
Void Localcmd(String command)
```

### NextEnt

Calls 'nextent' engine builtin \#47

```csharp
Edict NextEnt(Edict e)
```

### Particle

Calls 'particle' engine builtin \#48

```csharp
Void Particle(Vector3 origin, Vector3 direction, Float color, Float count)
```

### ChangeYaw

Calls 'changeyaw' engine builtin \#49

```csharp
Void ChangeYaw()
```

### VecToAngles

Calls 'vectoangles' engine builtin \#51

```csharp
Vector3 VecToAngles(Vector3 v)
```

### WriteByte

Calls 'WriteByte' engine builtin \#52

```csharp
Void WriteByte(Float to, Float f)
```

### WriteChar

Calls 'WriteChar' engine builtin \#53

```csharp
Void WriteChar(Float to, Float f)
```

### WriteShort

Calls 'WriteShort' engine builtin \#54

```csharp
Void WriteShort(Float to, Float f)
```

### WriteLong

Calls 'WriteLong' engine builtin \#55

```csharp
Void WriteLong(Float to, Float f)
```

### WriteCoord

Calls 'WriteCoord' engine builtin \#56

```csharp
Void WriteCoord(Float to, Float f)
```

### WriteAngle

Calls 'WriteAngle' engine builtin \#57

```csharp
Void WriteAngle(Float to, Float f)
```

### WriteString

Calls 'WriteString' engine builtin \#58

```csharp
Void WriteString(Float to, String f)
```

### WriteEntity

Calls 'WriteEntity' engine builtin \#59

```csharp
Void WriteEntity(Float to, Edict f)
```

### MoveToGoal

Calls 'movetogoal' engine builtin \#67

```csharp
Void MoveToGoal(Float step)
```

### PrecacheFile

Calls 'precache\_file' engine builtin \#68

```csharp
String PrecacheFile(String file)
```

### MakeStatic

Calls 'makestatic' engine builtin \#69

```csharp
Void MakeStatic(Edict entity)
```

### ChangeLevel

Calls 'changelevel' engine builtin \#70

```csharp
Void ChangeLevel(String level)
```

### CvarSet

Calls 'cvar\_set' engine builtin \#72

```csharp
Void CvarSet(String cvar, String value)
```

### CenterPrint

Calls 'centerprint' engine builtin \#73

```csharp
Void CenterPrint(Edict target, String text)
```

### AmbientSound

Calls 'ambientsound' engine builtin \#74

```csharp
Void AmbientSound(Vector3 pos, String sample, Float volume, Float attenuation)
```

### PrecacheModel2

Calls 'precache\_model2' engine builtin \#75

```csharp
String PrecacheModel2(String model)
```

### PrecacheSound2

Calls 'precache\_sound2' engine builtin \#76

```csharp
String PrecacheSound2(String sound)
```

### PrecacheFile2

Calls 'precache\_file2' engine builtin \#77

```csharp
String PrecacheFile2(String file)
```

### SetSpawnParameters

Calls 'setspawnparms' engine builtin \#78

```csharp
Void SetSpawnParameters(Edict edict)
```

### FinaleFinished

Calls 'finaleFinished' engine builtin \#79

```csharp
Void FinaleFinished(Edict killer, Edict kilee)
```

### LocalSound

Calls 'localsound' engine builtin \#80

```csharp
Void LocalSound(Edict entity, String snd)
```

### DrawPoint

Calls 'draw\_point' engine builtin \#81

```csharp
Void DrawPoint(Vector3 point, Float colormap, Float lifetime, Bool depthtest)
```

### DrawLine

Calls 'draw\_line' engine builtin \#82

```csharp
Void DrawLine(Vector3 start, Vector3 end, Float colormap, Float lifetime, Bool depthtest)
```

### DrawArrow

Calls 'draw\_arrow' engine builtin \#83

```csharp
Void DrawArrow(Vector3 start, Vector3 end, Float colormap, Float size, Float lifetime, Bool depthtest)
```

### DrawRay

Calls 'draw\_ray' engine builtin \#84

```csharp
Void DrawRay(Vector3 start, Vector3 direction, Float length, Float colormap, Float size, Float lifetime, Bool depthtest)
```

### DrawCircle

Calls 'draw\_circle' engine builtin \#85

```csharp
Void DrawCircle(Vector3 origin, Float radius, Float colormap, Float lifetime, Bool depthtest)
```

### DrawBounds

Calls 'draw\_bounds' engine builtin \#86

```csharp
Void DrawBounds(Vector3 min, Vector3 max, Float colormap, Float lifetime, Bool depthtest)
```

### DrawWorldText

Calls 'draw\_worldtext' engine builtin \#87

```csharp
Void DrawWorldText(String text, Vector3 origin, Float size, Float lifetime, Bool depthtest)
```

### DrawSphere

Calls 'draw\_sphere' engine builtin \#88

```csharp
Void DrawSphere(Vector3 origin, Float radius, Float colormap, Float lifetime, Bool depthtest)
```

### DrawCylinder

Calls 'draw\_cylinder' engine builtin \#89

```csharp
Void DrawCylinder(Vector3 origin, Float halfHeight, Float radius, Float colormap, Float lifetime, Bool depthtest)
```

### CenterPrint2

Calls 'centerprint2' engine builtin \#90

```csharp
Void CenterPrint2(Edict client, String text)
```

### BPrint2

Calls 'bprint2' engine builtin \#91

```csharp
Void BPrint2(String text)
```

### SPrint2

Calls 'sprint2' engine builtin \#92

```csharp
Void SPrint2(Edict client, String text)
```

### CheckExtension

Calls 'checkextension' engine builtin \#99

```csharp
Bool CheckExtension(String extensionName)
```

### ByIndexVoid

Calls an engine builtin by index that returns void.

```csharp
Void ByIndexVoid(Int index, Object[] arguments)
```

### ByIndexString

Calls an engine builtin by index that returns a string.

```csharp
String ByIndexString(Int index, Object[] arguments)
```

### ByIndexFloat

Calls an engine builtin by index that returns a float.

```csharp
Float ByIndexFloat(Int index, Object[] arguments)
```

## Console

### Print

Prints some text to the console.  
            Note that this method does not include the newline character at the end. Make sure you add it yourself whenever you're done, otherwise your text might not appear correctly.

```csharp
Void Print(String text, Uint? color = null)
```

### PrintLine

Prints a line of text to the console.

```csharp
Void PrintLine(String text, Uint? color = null)
```

## Cvars

### Register

```csharp
Cvar Register(String name, String defaultValue, String description = "", Int flags = 0, Float min = 0, Float max = 1)
```

### Get

```csharp
Cvar Get(String name)
```

### GetFloatValue

```csharp
Float GetFloatValue(IntPtr cvarReference, Int defaultValue = 0)
```

### GetBoolValue

```csharp
Bool GetBoolValue(IntPtr cvarReference, Bool defaultValue = False)
```

### GetStringValue

```csharp
String GetStringValue(IntPtr cvarReference)
```

## Debug

### Break

Triggers a debugger breakpoint.

```csharp
Void Break(String breakpointName, Object[] args)
```

## Game

### Properties

#### Mod (Read\-only)

Type: `String`

Returns the current game. Eg: id1, mg1, rogue, fortress...

#### ModFolder (Read\-only)

Type: `String`

Returns the full path to the mod folder.

## Hooks

### RegisterQC

```csharp
Void RegisterQC(String name, LuaFunction func)
```

### DeregisterQC

```csharp
Bool DeregisterQC(String name, LuaFunction func)
```

### RegisterQCPost

```csharp
Void RegisterQCPost(String name, LuaFunction func)
```

### DeregisterQCPost

```csharp
Bool DeregisterQCPost(String name, LuaFunction func)
```

### Register

```csharp
Void Register(String name, LuaFunction func)
```

### Deregister

```csharp
Bool Deregister(String name, LuaFunction func)
```

### Properties

#### QCHooks (Read\-only)

Type: `Dictionary`2`

#### QCHooksPost (Read\-only)

Type: `Dictionary`2`

#### EventHooks (Read\-only)

Type: `Dictionary`2`

## QC

### CallFunction

Calls a QC function based on name.

```csharp
Void CallFunction(String name, Object[] parameters)
```

### FindFunction

Finds a QC function by name and returns a  object.

```csharp
QCFunction FindFunction(String name)
```

### GetFloat

```csharp
Float GetFloat(Value location)
```

### GetInt

```csharp
Int GetInt(Value location)
```

### GetVector

```csharp
Vector3 GetVector(Value location)
```

### GetString

```csharp
String GetString(Value location)
```

### GetEdict

```csharp
Edict GetEdict(Value location)
```

### SetFloat

```csharp
Void SetFloat(Value location, Float value)
```

### SetInt

```csharp
Void SetInt(Value location, Int value)
```

### SetString

```csharp
Void SetString(Value location, String value)
```

### SetVector

```csharp
Void SetVector(Value location, Vector3 value)
```

### SetEdict

```csharp
Void SetEdict(Value location, Edict value)
```

### GetFieldType

Returns the type of an entity field.

```csharp
FieldType GetFieldType(String fieldName)
```

### Properties

#### Self

Type: `Edict`

#### World

Type: `Edict`

#### Other

Type: `Edict`

#### MsgEntity

Type: `Edict`

#### V\_Forward

Type: `Vector3`

#### V\_Up

Type: `Vector3`

#### V\_Right

Type: `Vector3`

#### KilledMonsters

Type: `Float`

#### MapName (Read\-only)

Type: `String`

#### Time (Read\-only)

Type: `Float`

#### TraceEndPosition

Type: `Vector3`

#### TraceEnt

Type: `Edict`

#### TraceFraction

Type: `Float`

## QCFunction

### Call

Invoke the QC function, with any parameters.

```csharp
Void Call(Object[] parameters)
```

### Properties

#### Index (Read\-only)

Type: `Int`

Index of the QC function

## Server

### GetClient

Gets a specific client by their index

```csharp
ServerClient GetClient(Int index)
```

### GetClients

Gets a list of all clients in the server. Active or not.

```csharp
ServerClient[] GetClients()
```

### Properties

#### Map (Read\-only)

Type: `String`

Gets the current map name

#### GamemodeName

Type: `String`

Gets or sets the gamemode name (eg: Deathmatch, Cooperative, Horde, ...)

#### MaxClients (Read\-only)

Type: `Int`

## Timers

### In

Sets a function to be called in a specified amount of game time.

```csharp
Int In(Float time, LuaFunction func, Object[] args)
```

### At

Sets a function to be called at a specific game time.

```csharp
Int At(Float time, LuaFunction func, Object[] args)
```

### Stop

Stops a timer

```csharp
Void Stop(Int id)
```
