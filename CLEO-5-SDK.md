# CLEO 5 SDK

## Overview

CLEO 5 is a library for Grand Theft Auto: San Andreas that allows developers to create custom scripts and extend the game's functionality. This documentation covers SDK for creating CLEO plugins.

**Version:** 5.1.0  
**Copyright:** © 2025 Seemann, Alien, Deji, Miran

## Table of Contents

- [Version Information](#version-information)
- [Enumerations](#enumerations)
  - [Version Enums](#version-enums)
  - [Data Types](#data-types)
  - [Callbacks](#callbacks)
  - [Other Enums](#other-enums)
- [Constants](#constants)
- [Data Structures](#data-structures)
- [CRunningScript Class](#crunningscript-class)
  - [Status Methods](#status-methods)
  - [Variable Access](#variable-access)
  - [Script Control](#script-control)
  - [Data Reading](#data-reading)
  - [Type Checking](#type-checking-functions)
  - [Type Conversion](#type-conversion-functions)
- [SDK Functions](#sdk-functions)
  - [Core Functions](#core-functions)
    - `CLEO_GetVersion()`
    - `CLEO_GetVersionStr()`
    - `CLEO_GetGameVersion()`
  - [Opcode Functions](#opcode-functions)
    - `CLEO_RegisterOpcode()`
    - `CLEO_RegisterCommand()`
    - `CLEO_CallNativeOpcode()`
  - [Script Management](#script-management)
    - `CLEO_IsScriptRunning()`
    - `CLEO_GetScriptFilename()`
    - `CLEO_GetScriptInfoStr()`
    - `CLEO_CreateCustomScript()`
    - `CLEO_TerminateScript()`
    - `CLEO_GetScriptByName()`
  - [Parameter Handling](#parameter-handling)
    - Reading: `CLEO_GetIntOpcodeParam()`, `CLEO_GetFloatOpcodeParam()`, `CLEO_ReadStringOpcodeParam()`, `CLEO_RetrieveOpcodeParams()`
    - Writing: `CLEO_SetIntOpcodeParam()`, `CLEO_SetFloatOpcodeParam()`, `CLEO_WriteStringOpcodeParam()`
    - Peeking: `CLEO_PeekIntOpcodeParam()`, `CLEO_PeekFloatOpcodeParam()`
  - [File System Functions](#file-system-functions)
    - `CLEO_ResolvePath()`
    - `CLEO_ListDirectory()`
    - `CLEO_GetGameDirectory()`
    - `CLEO_GetUserDirectory()`
  - [Utility Functions](#utility-functions)
    - `CLEO_Log()`
    - `CLEO_RegisterCallback()`
    - `CLEO_UnregisterCallback()`
    - `CLEO_StringListFree()`
- [CLEO_Utils.h Helper Library](#cleo_utilsh-helper-library)
  - [Setup Requirements](#setup-requirements)
  - [Logging and Error Handling](#logging-and-error-handling)
    - Macros: `TRACE()`, `LOG_WARNING()`, `SHOW_ERROR()`, `OPCODE_CONDITION_RESULT()`
  - [Opcode Parameter Macros](#opcode-parameter-macros)
    - Inspection: `OPCODE_PEEK_PARAM_TYPE()`, `OPCODE_PEEK_VARARG_COUNT()`
    - Reading: `OPCODE_READ_PARAM_*()` family
    - Writing: `OPCODE_WRITE_PARAM_*()` family
  - [String Utilities](#string-utilities)
    - `StringPrintf()`, `StringStartsWith()`, `StringEndsWith()`
    - `StringSplit()`, `StringRemoveFormatting()`, `StringToLower()`
    - `ScriptInfoStr()`
  - [File Path Utilities](#file-path-utilities)
    - `FilepathNormalize()`, `FilepathRemoveParent()`
    - `FilepathGetParent()`, `FilepathIsSafe()`
    - `GetConfigFilename()`
  - [Validation Functions](#validation-functions)
    - Handle validation: `IsObjectHandleValid()`, `IsPedHandleValid()`, `IsVehicleHandleValid()`
    - Other: `IsPlayerIdValid()`, `IsLegacyScript()`, `PluginCheckCleoVersion()`
  - [Memory Utilities](#memory-utilities)
    - `MemPatch` class, `MemPatchJump()`, `MemPatchCall()`
    - `CreateStringList()`

---

## Version Information

The SDK uses a versioning system with main, major, and minor components:

```cpp
#define CLEO_VERSION_MAIN   5
#define CLEO_VERSION_MAJOR  1
#define CLEO_VERSION_MINOR  0
```

The combined version is calculated as: `(MAIN << 24) | (MAJOR << 16) | (MINOR << 8)`

---

## Enumerations

### Version Enums

#### eCLEO_Version

Represents different CLEO versions for compatibility checking:

| Value            | Description                         |
| ---------------- | ----------------------------------- |
| `CLEO_VER_3`     | CLEO version 3.x (0x03000000)       |
| `CLEO_VER_4_MIN` | Minimum CLEO 4 version (0x04000000) |
| `CLEO_VER_4_2`   | CLEO version 4.2 (0x04020000)       |
| `CLEO_VER_4_3`   | CLEO version 4.3 (0x04030000)       |
| `CLEO_VER_4_4`   | CLEO version 4.4 (0x04040000)       |
| `CLEO_VER_4`     | Alias for CLEO_VER_4_4              |
| `CLEO_VER_5`     | CLEO version 5.x (0x05000000)       |
| `CLEO_VER_CUR`   | Current CLEO version                |

#### eGameVersion

Identifies the game version:

| Value      | Description                     |
| ---------- | ------------------------------- |
| `GV_US10`  | 1.0 US version                  |
| `GV_US11`  | 1.01 US version (not supported) |
| `GV_EU10`  | 1.0 EU version                  |
| `GV_EU11`  | 1.01 EU version                 |
| `GV_STEAM` | Steam version                   |
| `GV_TOTAL` | Total number of versions        |
| `GV_UNK`   | Unknown version (-1)            |

### Data Types

#### eDataType

Operand types used in scripts:

| Type                      | Value | Description                       |
| ------------------------- | ----- | --------------------------------- |
| `DT_END`                  | 0     | Variable arguments end marker     |
| `DT_DWORD`                | 1     | 32-bit integer literal            |
| `DT_VAR`                  | 2     | Global variable ($)               |
| `DT_LVAR`                 | 3     | Local variable (@)                |
| `DT_BYTE`                 | 4     | 8-bit integer literal             |
| `DT_WORD`                 | 5     | 16-bit integer literal            |
| `DT_FLOAT`                | 6     | 32-bit float literal              |
| `DT_VAR_ARRAY`            | 7     | Global array $(,)                 |
| `DT_LVAR_ARRAY`           | 8     | Local array @(,)                  |
| `DT_TEXTLABEL`            | 9     | String up to 7 characters         |
| `DT_VAR_TEXTLABEL`        | 10    | Global short string variable s$   |
| `DT_LVAR_TEXTLABEL`       | 11    | Local short string variable @s    |
| `DT_VAR_TEXTLABEL_ARRAY`  | 12    | Global short string array s$(,)   |
| `DT_LVAR_TEXTLABEL_ARRAY` | 13    | Local short string array @s(,)    |
| `DT_VARLEN_STRING`        | 14    | Variable-length string literal "" |
| `DT_STRING`               | 15    | String up to 15 characters        |
| `DT_VAR_STRING`           | 16    | Global long string variable v$    |
| `DT_LVAR_STRING`          | 17    | Local long string variable @v     |
| `DT_VAR_STRING_ARRAY`     | 18    | Global long string array v$(,)    |
| `DT_LVAR_STRING_ARRAY`    | 19    | Local long string array @v(,)     |
| `DT_INVALID`              | 0xFF  | Invalid type (CLEO internal)      |

#### eArrayDataType

Array element types:

| Type            | Description                       |
| --------------- | --------------------------------- |
| `ADT_INT`       | Integer array element             |
| `ADT_FLOAT`     | Float array element               |
| `ADT_TEXTLABEL` | 8-character string array element  |
| `ADT_STRING`    | 16-character string array element |
| `ADT_NONE`      | No array type (0xFF)              |

### Callbacks

#### eCallbackId

Callback types for event handling:

| Callback                    | Value | Function Signature                                                                     | Description                                 |
| --------------------------- | ----- | -------------------------------------------------------------------------------------- | ------------------------------------------- |
| `GameBegin`                 | 0     | `void WINAPI OnGameBegin(DWORD saveSlot)`                                              | Game session started (-1 if new game)       |
| `GameProcessBefore`         | 1     | `void WINAPI OnGameProcessBefore()`                                                    | Before frame processing                     |
| `GameProcessAfter`          | 14    | `void WINAPI OnGameProcessAfter()`                                                     | After frame processing                      |
| `GameEnd`                   | 2     | `void WINAPI OnGameEnd()`                                                              | Game session ended                          |
| `ScriptsLoaded`             | 3     | `void WINAPI OnScriptsLoaded()`                                                        | All scripts loaded                          |
| `ScriptsFinalize`           | 4     | `void WINAPI OnScriptsFinalize()`                                                      | Scripts deleted                             |
| `ScriptRegister`            | 5     | `void WINAPI OnScriptRegister(CRunningScript*)`                                        | Script created                              |
| `ScriptUnregister`          | 6     | `void WINAPI OnScriptUnregister(CRunningScript*)`                                      | Before script deletion                      |
| `ScriptProcessBefore`       | 7     | `bool WINAPI OnScriptProcessBefore(CRunningScript*)`                                   | Before script processing                    |
| `ScriptProcessAfter`        | 15    | `void WINAPI OnScriptProcessAfter(CRunningScript*)`                                    | After script processing                     |
| `ScriptOpcodeProcessBefore` | 8     | `OpcodeResult WINAPI OnScriptOpcodeProcessBefore(CRunningScript*, DWORD)`              | Before opcode execution                     |
| `ScriptOpcodeProcessAfter`  | 9     | `OpcodeResult WINAPI OnScriptOpcodeProcessAfter(CRunningScript*, DWORD, OpcodeResult)` | After opcode execution                      |
| `ScriptDraw`                | 10    | `void WINAPI OnScriptDraw(bool beforeFade)`                                            | Script drawing                              |
| `DrawingFinished`           | 11    | `void WINAPI OnDrawingFinished()`                                                      | After rendering, before screen presentation |
| `Log`                       | 12    | `void OnLog(eLogLevel level, const char* msg)`                                         | Log message event                           |
| `MainWindowFocus`           | 13    | `void WINAPI OnMainWindowFocus(bool active)`                                           | Window focus changed                        |

### Other Enums

#### eLogLevel

Log severity levels:

| Level     | Description            |
| --------- | ---------------------- |
| `None`    | No logging             |
| `Error`   | Errors and warnings    |
| `Debug`   | Debug mode/user traces |
| `Default` | All log messages       |

#### OpcodeResult

Opcode execution results:

| Result         | Value | Description         |
| -------------- | ----- | ------------------- |
| `OR_NONE`      | -2    | No result           |
| `OR_ERROR`     | -1    | Error occurred      |
| `OR_CONTINUE`  | 0     | Continue execution  |
| `OR_INTERRUPT` | 1     | Interrupt execution |

#### eLogicalOperation

Logical operations for conditional expressions:

| Operation            | Range | Description             |
| -------------------- | ----- | ----------------------- |
| `NONE`               | 0     | No operation            |
| `ANDS_1` to `ANDS_8` | 1-8   | Number of AND operators |
| `ORS_1` to `ORS_8`   | 21-28 | Number of OR operators  |

---

## Constants

### String Length

- `MAX_STR_LEN`: Maximum string parameter length (0xFF = 255 characters)

### Virtual Path Prefixes

| Prefix       | Description                 |
| ------------ | --------------------------- |
| `"root:"`    | Game root directory         |
| `"user:"`    | Game save directory         |
| `"."`        | Current script directory    |
| `"cleo:"`    | game\cleo directory         |
| `"modules:"` | game\cleo\modules directory |

---

## Data Structures

### SCRIPT_VAR Union

A union for storing different parameter types:

```cpp
union SCRIPT_VAR {
    DWORD dwParam;    // 32-bit unsigned integer
    short wParam;     // 16-bit signed integer
    WORD usParam;     // 16-bit unsigned integer
    BYTE ucParam;     // 8-bit unsigned integer
    char cParam;      // 8-bit signed char
    bool bParam;      // Boolean
    int nParam;       // 32-bit signed integer
    float fParam;     // 32-bit float
    void* pParam;     // Generic pointer
    char* pcParam;    // String pointer
};
```

### StringList Structure

Container for string arrays:

```cpp
struct StringList {
    DWORD count;      // Number of strings
    char** strings;   // Array of string pointers
};
```

---

## CRunningScript Class

The main class representing a running script instance.

### Class Members

| Member               | Type              | Offset | Description                    |
| -------------------- | ----------------- | ------ | ------------------------------ |
| `Next`               | CRunningScript\*  | 0x00   | Next script in queue           |
| `Previous`           | CRunningScript\*  | 0x04   | Previous script in queue       |
| `Name`               | char[8]           | 0x08   | Script name (from 03A4 opcode) |
| `BaseIP`             | void\*            | 0x10   | Script base pointer            |
| `CurrentIP`          | BYTE\*            | 0x14   | Current instruction pointer    |
| `Stack`              | BYTE\*[8]         | 0x18   | Return stack                   |
| `SP`                 | WORD              | 0x38   | Stack pointer                  |
| `LocalVar`           | SCRIPT_VAR[32]    | 0x3C   | Local variables                |
| `Timers`             | DWORD[2]          | 0xBC   | Script timers                  |
| `bIsActive`          | bool              | 0xC4   | Active status                  |
| `bCondResult`        | bool              | 0xC5   | Condition result               |
| `bUseMissionCleanup` | bool              | 0xC6   | Mission cleanup flag           |
| `bIsExternal`        | bool              | 0xC7   | External script flag           |
| `bTextBlockOverride` | bool              | 0xC8   | Text block override            |
| `bExternalType`      | BYTE              | 0xC9   | External type                  |
| `WakeTime`           | DWORD             | 0xCC   | Wake time after wait           |
| `LogicalOp`          | eLogicalOperation | 0xD0   | Logical operation              |
| `NotFlag`            | bool              | 0xD2   | NOT flag                       |
| `bWastedBustedCheck` | bool              | 0xD3   | Wasted/busted check            |
| `bWastedOrBusted`    | bool              | 0xD4   | Player wasted/busted           |
| `SceneSkipIP`        | void\*            | 0xD8   | Scene skip label               |
| `bIsMission`         | bool              | 0xDC   | Mission script flag            |
| `ScmFunction`        | WORD              | 0xDD   | SCM function ID                |
| `bIsCustom`          | bool              | 0xDF   | CLEO script flag               |


---

### Key Methods

#### Status Methods

| Function | Description |
|----------|-------------|
| `bool IsActive()` | Check if script is active |
| `bool IsExternal()` | Check if script is external |
| `bool IsMission()` | Check if script is a mission |
| `bool IsCustom()` | Check if script is a CLEO script |

#### Variable Access

| Function | Description |
|----------|-------------|
| `SCRIPT_VAR* GetVarPtr()` | Get pointer to local variables |
| `int GetIntVar(int i)` | Get integer variable value |
| `void SetIntVar(int i, int v)` | Set integer variable value |
| `void SetFloatVar(int i, float v)` | Set float variable value |

#### Script Control

| Function | Description |
|----------|-------------|
| `void Jump(int offset)` | Jump to label |
| `OpcodeResult Suspend()` | Suspend script execution forever |
| `void SetConditionResult(bool result)` | Set condition result |

#### Data Reading

| Function | Description |
|----------|-------------|
| `BYTE ReadByte()` | Read byte and advance pointer |
| `WORD ReadWord()` | Read word and advance pointer |
| `DWORD ReadDword()` | Read dword and advance pointer |
| `eDataType PeekDataType()` | Peek next data type without advancing |

#### Type Checking Functions

| Function                  | Description                                          |
| ------------------------- | ---------------------------------------------------- |
| `IsImmInteger(eDataType)` | Check if type is immediate integer (byte/word/dword) |
| `IsImmFloat(eDataType)`   | Check if type is immediate float                     |
| `IsImmString(eDataType)`  | Check if type is immediate string                    |
| `IsVarString(eDataType)`  | Check if type is string variable                     |
| `IsVariable(eDataType)`   | Check if type can carry int/float/pointer            |
| `IsArray(eDataType)`      | Check if type is an array                            |

#### Type Conversion Functions

| Function                               | Description                                |
| -------------------------------------- | ------------------------------------------ |
| `ToStr(eDataType)`                     | Convert data type to string representation |
| `ToKindStr(eDataType, eArrayDataType)` | Get simplified type kind string            |

---

## SDK Functions

### Core Functions

#### Version and System Information

| Function | Description |
|----------|-------------|
| `DWORD WINAPI CLEO_GetVersion()` | Returns the CLEO version number |
| `LPCSTR WINAPI CLEO_GetVersionStr()` | Returns version string (e.g., "5.0.0-alpha.1") |
| `eGameVersion WINAPI CLEO_GetGameVersion()` | Returns the detected game version |

### Opcode Functions

#### Registration

| Function | Description |
|----------|-------------|
| `BOOL WINAPI CLEO_RegisterOpcode(WORD opcode, CustomOpcodeHandler callback)` | Register a custom opcode handler |
| `BOOL WINAPI CLEO_RegisterCommand(const char* commandName, CustomOpcodeHandler callback)` | Register a command by name (uses sa.json for opcode mapping) |
| `OpcodeResult WINAPI CLEO_CallNativeOpcode(CRunningScript* script, WORD opcode)` | Call the original unhooked opcode handler |

### Script Management

#### Script Information

| Function | Description |
|----------|-------------|
| `BOOL WINAPI CLEO_IsScriptRunning(const CRunningScript* thread)` | Check if a script is currently running |
| `LPCSTR WINAPI CLEO_GetScriptFilename(const CRunningScript* thread)` | Get script filename (returns nullptr if invalid) |
| `void WINAPI CLEO_GetScriptInfoStr(CRunningScript* thread, bool currLineInfo, char* buf, DWORD bufSize)` | Get formatted script information string |

#### Script Creation and Control

| Function | Description |
|----------|-------------|
| `CRunningScript* WINAPI CLEO_CreateCustomScript(CRunningScript* fromThread, const char* filePath, int label)` | Create a new custom script |
| `void WINAPI CLEO_TerminateScript(CRunningScript* thread)` | Terminate a running script |
| `CRunningScript* WINAPI CLEO_GetScriptByName(const char* threadName, BOOL standardScripts, BOOL customScripts, DWORD resultIndex = 0)` | Find script by name (can be called multiple times for multiple results) |

### Parameter Handling

#### Reading Parameters

| Function | Description |
|----------|-------------|
| `DWORD WINAPI CLEO_GetIntOpcodeParam(CRunningScript* thread)` | Read integer parameter and advance script |
| `float WINAPI CLEO_GetFloatOpcodeParam(CRunningScript* thread)` | Read float parameter and advance script |
| `LPCSTR WINAPI CLEO_ReadStringOpcodeParam(CRunningScript* thread, char* buff = nullptr, int buffSize = 0)` | Read string parameter into buffer (null-terminated) |
| `void WINAPI CLEO_RetrieveOpcodeParams(CRunningScript* thread, int count)` | Read multiple parameters into opcodeParams array |

#### Writing Parameters

| Function | Description |
|----------|-------------|
| `void WINAPI CLEO_SetIntOpcodeParam(CRunningScript* thread, DWORD value)` | Write integer parameter |
| `void WINAPI CLEO_SetFloatOpcodeParam(CRunningScript* thread, float value)` | Write float parameter |
| `void WINAPI CLEO_WriteStringOpcodeParam(CRunningScript* thread, const char* str)` | Write string parameter |

#### Peeking Parameters (Non-advancing)

| Function | Description |
|----------|-------------|
| `DWORD WINAPI CLEO_PeekIntOpcodeParam(CRunningScript* thread)` | Peek integer value without advancing script |
| `float WINAPI CLEO_PeekFloatOpcodeParam(CRunningScript* thread)` | Peek float value without advancing script |

### File System Functions

| Function | Description |
|----------|-------------|
| `void WINAPI CLEO_ResolvePath(CRunningScript* thread, char* inOutPath, DWORD pathMaxLen)` | Convert virtual path to absolute file system path |
| `StringList WINAPI CLEO_ListDirectory(CRunningScript* thread, const char* searchPath, BOOL listDirs, BOOL listFiles)` | List directory contents (supports wildcards) |
| `LPCSTR WINAPI CLEO_GetGameDirectory()` | Get absolute game directory path |
| `LPCSTR WINAPI CLEO_GetUserDirectory()` | Get absolute user files directory path |

### Utility Functions

| Function | Description |
|----------|-------------|
| `void WINAPI CLEO_Log(eLogLevel level, const char* msg)` | Add message to CLEO log |
| `void WINAPI CLEO_RegisterCallback(eCallbackId id, void* func)` | Register a callback function |
| `void WINAPI CLEO_UnregisterCallback(eCallbackId id, void* func)` | Unregister a callback function |
| `void WINAPI CLEO_StringListFree(StringList list)` | Free resources used by StringList container |

---

## Usage Examples

### Registering a Custom Opcode

```cpp
OpcodeResult __stdcall MyOpcodeHandler(CRunningScript* script) {
    // Read parameters
    int param1 = CLEO_GetIntOpcodeParam(script);
    float param2 = CLEO_GetFloatOpcodeParam(script);

    // Process...

    // Set result
    CLEO_SetIntOpcodeParam(script, result);

    return OR_CONTINUE;
}

// Register the opcode
CLEO_RegisterOpcode(0x0DD0, MyOpcodeHandler);
```

### Creating a Custom Script

```cpp
CRunningScript* newScript = CLEO_CreateCustomScript(
    parentScript,
    "cleo:\\MyScript.cs",
    0  // start label
);

if (newScript) {
    // Script created successfully
}
```

### Working with Callbacks

```cpp
void WINAPI OnGameBegin(DWORD saveSlot) {
    if (saveSlot == -1) {
        // New game started
    } else {
        // Game loaded from save slot
    }
}

// Register callback
CLEO_RegisterCallback(eCallbackId::GameBegin, OnGameBegin);
```

---

## CLEO_Utils.h Helper Library

The `CLEO_Utils.h` header provides utility functions and macros to simplify CLEO plugin development with error handling, parameter validation, and common operations.

### Setup Requirements

To use `CLEO_Utils.h` in your CLEO plugin project, configure your build settings:

**Additional Include Directories:**

```
$(PLUGIN_SDK_DIR)\plugin_sa\
$(PLUGIN_SDK_DIR)\shared\game\
$(PLUGIN_SDK_DIR)\plugin_sa\game_sa\
```

**Preprocessor Definitions:**

```
GTASA
TARGET_NAME=R"($(TargetName))"
```

**Note:** Depending on the functions used, you may need to add `CPools.cpp` from the GTA Plugin SDK to your project files.

### Logging and Error Handling

#### Basic Logging Macros

| Macro                              | Description                                                              |
| ---------------------------------- | ------------------------------------------------------------------------ |
| `TRACE(format, ...)`               | Log message to file (can be displayed on screen via DebugUtils.ini)      |
| `LOG_WARNING(script, format, ...)` | Display warning on screen and log to file (not shown for legacy scripts) |
| `SHOW_ERROR(format, ...)`          | Show message box and log to file                                         |
| `SHOW_ERROR_COMPAT(format, ...)`   | Show error with legacy mode compatibility tip                            |

#### Condition Result Macro

```cpp
OPCODE_CONDITION_RESULT(value)  // Set opcode's logical/condition result
```

### Opcode Parameter Macros

These macros simplify parameter handling in opcode implementations with automatic type validation and error handling. They expand to multiple lines, so cannot be used where single statements are expected (e.g., if conditions without braces).

#### Parameter Inspection

| Macro                         | Description                               |
| ----------------------------- | ----------------------------------------- |
| `OPCODE_PEEK_PARAM_TYPE()`    | Get next parameter type without advancing |
| `OPCODE_PEEK_VARARG_COUNT()`  | Get count of remaining variable arguments |
| `OPCODE_SKIP_PARAMS(count)`   | Skip X parameters                         |
| `OPCODE_SKIP_VARARG_PARAMS()` | Skip all remaining variable arguments     |

#### Reading Input Parameters

All read macros perform type validation and suspend the script on error.

**Basic Types:**

```cpp
OPCODE_READ_PARAM_BOOL()           // Read boolean value
OPCODE_READ_PARAM_INT8()           // Read signed 8-bit integer
OPCODE_READ_PARAM_UINT8()          // Read unsigned 8-bit integer
OPCODE_READ_PARAM_INT16()          // Read signed 16-bit integer
OPCODE_READ_PARAM_UINT16()         // Read unsigned 16-bit integer
OPCODE_READ_PARAM_INT()            // Read signed 32-bit integer
OPCODE_READ_PARAM_UINT()           // Read unsigned 32-bit integer
OPCODE_READ_PARAM_FLOAT()          // Read float value
OPCODE_READ_PARAM_ANY32()          // Read any 32-bit value (int or float)
```

**String Parameters:**

```cpp
OPCODE_READ_PARAM_STRING(varName)
// Creates: const char* varName pointing to null-terminated string

OPCODE_READ_PARAM_STRING_LEN(varName, maxLength)
// Creates: const char* varName with length clamped to maxLength

OPCODE_READ_PARAM_STRING_FORMATTED(varName)
// Reads format string and var-args
// Creates: char varName[] with formatted text
// Creates: char* varNameOk (nullptr if invalid)

OPCODE_READ_PARAMS_FORMATTED(format, varName)
// Uses provided format for var-args
// Creates: char varName[] with formatted text
// Creates: char* varNameOk (nullptr if invalid)

OPCODE_READ_PARAM_FILEPATH(varName)
// Creates: const char* varName with resolved and validated file path
```

**Validated Handle Parameters:**

```cpp
OPCODE_READ_PARAM_PTR()             // Read and validate memory pointer
OPCODE_READ_PARAM_OBJECT_HANDLE()   // Read and validate object handle
OPCODE_READ_PARAM_PED_HANDLE()      // Read and validate ped/actor handle
OPCODE_READ_PARAM_VEHICLE_HANDLE()  // Read and validate vehicle handle
OPCODE_READ_PARAM_PLAYER_ID()       // Read and validate player ID
```

**Output Variable Parameters (for mixed param order):**

```cpp
OPCODE_READ_PARAM_OUTPUT_VAR_INT()    // Get int* for later writing
OPCODE_READ_PARAM_OUTPUT_VAR_FLOAT()  // Get float* for later writing
OPCODE_READ_PARAM_OUTPUT_VAR_ANY32()  // Get SCRIPT_VAR* for later writing
OPCODE_READ_PARAM_OUTPUT_VAR_STRING() // Get StringParamBufferInfo for later writing
```

#### Writing Output Parameters

All write macros perform type validation and suspend the script on error.

```cpp
OPCODE_WRITE_PARAM_BOOL(value)
OPCODE_WRITE_PARAM_INT8(value)
OPCODE_WRITE_PARAM_UINT8(value)
OPCODE_WRITE_PARAM_INT16(value)
OPCODE_WRITE_PARAM_UINT16(value)
OPCODE_WRITE_PARAM_INT(value)
OPCODE_WRITE_PARAM_UINT(value)
OPCODE_WRITE_PARAM_FLOAT(value)
OPCODE_WRITE_PARAM_ANY32(value)
OPCODE_WRITE_PARAM_STRING(value)
OPCODE_WRITE_PARAM_STRING_INFO(info, value)  // Using StringParamBufferInfo
OPCODE_WRITE_PARAM_PTR(value)
```

### String Utilities

#### String Manipulation Functions

| Function | Description |
|----------|-------------|
| `std::string StringPrintf(const char* format, ...)` | Format string with printf-style arguments |
| `bool StringStartsWith(const std::string_view str, const std::string_view prefix, bool caseSensitive = true)` | Check if string starts with prefix |
| `bool StringEndsWith(const std::string_view str, const std::string_view suffix, bool caseSensitive = true)` | Check if string ends with suffix |
| `void StringSplit(const std::string_view str, const std::string_view delimiters, std::vector<std::string>& output)` | Split string by delimiters into vector |
| `void StringRemoveFormatting(std::string& str)` | Remove GTA text formatting sequences (e.g., ~r~, ~b~) |
| `void StringToLower(std::string& str)` | Convert string to lowercase |
| `std::string ScriptInfoStr(CLEO::CRunningScript* thread)` | Get formatted script information string |

### File Path Utilities

#### Path Manipulation Functions

| Function | Description |
|----------|-------------|
| `void FilepathNormalize(std::string& path, bool normalizeCase = true)` | Normalize path: collapse parent refs, fix separators, optionally lowercase |
| `void FilepathRemoveParent(std::string& path, const std::string_view base)` | Remove parent directory prefix from path |
| `const std::string_view FilepathGetParent(const std::string_view str)` | Get path without last element |
| `bool FilepathIsSafe(CLEO::CRunningScript* thread, const char* path)` | Verify path is within game directories |
| `std::string GetConfigFilename()` | Get this plugin's config file path |

### Validation Functions

#### Handle Validation

| Function | Description |
|----------|-------------|
| `bool IsObjectHandleValid(DWORD handle)` | Validate game object handle |
| `bool IsPedHandleValid(DWORD handle)` | Validate character/ped handle |
| `bool IsVehicleHandleValid(DWORD handle)` | Validate vehicle handle |
| `bool IsPlayerIdValid(int id)` | Validate player ID (-1, 0, or 1) |

#### Script Version Check

| Function | Description |
|----------|-------------|
| `bool IsLegacyScript(CLEO::CRunningScript* thread)` | Check if script version is pre-CLEO 5 |
| `bool PluginCheckCleoVersion()` | Verify CLEO version compatibility |

### Memory Utilities

#### Memory Patching

| Function | Description |
|----------|-------------|
| `class MemPatch` | Class for saving and restoring memory patches |
| `MemPatch MemPatchJump(size_t position, void* jumpTarget)` | Create JMP patch at position, returns original bytes |
| `void* MemPatchCall(size_t position, void* newFunction)` | Create CALL patch at position, returns original target |

#### String List Creation

| Function | Description |
|----------|-------------|
| `template<typename T> StringList CreateStringList(const T& container)` | Convert container of strings to CLEO StringList |

### Usage Examples

#### Custom Opcode with Parameter Validation

```cpp
OpcodeResult __stdcall opcode_CreateEffect(CRunningScript* thread)
{
    // Read and validate parameters
    auto pedHandle = OPCODE_READ_PARAM_PED_HANDLE();
    auto effectId = OPCODE_READ_PARAM_INT();
    auto duration = OPCODE_READ_PARAM_FLOAT();
    OPCODE_READ_PARAM_STRING(effectName);

    // Process the effect...
    bool success = CreateEffect(pedHandle, effectId, duration, effectName);

    // Set condition result
    OPCODE_CONDITION_RESULT(success);

    // Write output
    OPCODE_WRITE_PARAM_INT(effectHandle);

    return OR_CONTINUE;
}
```

#### Safe File Operations

```cpp
OpcodeResult __stdcall opcode_ReadFile(CRunningScript* thread)
{
    OPCODE_READ_PARAM_FILEPATH(filepath);  // Automatically validated
    auto* outputVar = OPCODE_READ_PARAM_OUTPUT_VAR_STRING();

    if (FilepathIsSafe(thread, filepath))
    {
        std::string content = ReadFileContent(filepath);
        OPCODE_WRITE_PARAM_STRING_INFO(outputVar, content.c_str());
    }
    else
    {
        LOG_WARNING(thread, "Unsafe file path: %s", filepath);
        return thread->Suspend();
    }

    return OR_CONTINUE;
}
```

#### Formatted String Reading

```cpp
OpcodeResult __stdcall opcode_PrintFormatted(CRunningScript* thread)
{
    OPCODE_READ_PARAM_STRING_FORMATTED(message);

    if (messageOk)  // Automatically created by macro
    {
        DisplayMessage(message);
    }
    else
    {
        SHOW_ERROR("Invalid format string in script %s",
                   ScriptInfoStr(thread).c_str());
        return thread->Suspend();
    }

    return OR_CONTINUE;
}
```

---

## Notes

- CLEO 5 supports GTA SA 1.0 US only
- Use CLEO_ResolvePath for file operations to ensure ModLoader compatibility
- String buffers have a maximum length of 255 characters (MAX_STR_LEN)
- CLEO_Utils.h macros expand to multiple lines - use braces with if statements
- Memory addresses below 0x10000 are considered invalid (Windows reserved)

---
