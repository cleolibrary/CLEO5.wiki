# IniFiles Comparison

## Implementation

### CLEO4

| Function | API Used | Parsing Method |
|----------|----------|----------------|
| **INT** | `GetPrivateProfileInt()` | Windows API handles parsing |
| **FLOAT** | `GetPrivateProfileString()` + `atof()` | String read, then C stdlib conversion |

### CLEO5

| Function | API Used | Parsing Method |
|----------|----------|----------------|
| **INT** | `GetPrivateProfileString()` + `strtol()` | Manual parsing with hex support |
| **FLOAT** | `GetPrivateProfileString()` + `strtof()`/`strtol()` | Manual parsing with hex support |

---

## Success Cases


| Case | Input | CLEO4 INT | CLEO4 FLOAT | CLEO5 INT | CLEO5 INT (COMPAT) | CLEO5 FLOAT | CLEO5 FLOAT (COMPAT) |
|------|-------|-----------|-------------|-----------|-------------------|-------------|---------------------|
| Positive integer | `42` | ✅ `42` | ✅ `42.0` | ✅ `42` | ✅ `42` | ✅ `42.0` | ✅ `42.0` |
| Negative integer | `-42` | ✅ `-42` | ✅ `-42.0` | ✅ `-42` | ✅ `-42` | ✅ `-42.0` | ✅ `-42.0` |
| Float value | `50.0` | ✅ `50`³ | ✅ `50.0` | ✅ `50` | ✅ `50` | ✅ `50.0` | ✅ `50.0` |
| Negative float | `-50.0` | ✅ `-50`³ | ✅ `-50.0` | ✅ `-50` | ✅ `-50` | ✅ `-50.0` | ✅ `-50.0` |


## Failure Cases
| Case | Input | CLEO4 INT | CLEO4 FLOAT | CLEO5 INT | CLEO5 INT (COMPAT) | CLEO5 FLOAT | CLEO5 FLOAT (COMPAT) |
|------|-------|-----------|-------------|-----------|-------------------|-------------|---------------------|
| File not found | N/A | ❌ `0x80000000` | ❌ skip | ❌ skip | ❌ `0x80000000` | ❌ skip | ❌ skip |
| Invalid file (binary) | N/A | ❌ `0x80000000` | ❌ skip | ❌ skip | ❌ `0x80000000` | ❌ skip | ❌ skip |
| Key not found | N/A | ❌ `0x80000000` | ❌ skip | ❌ skip | ❌ `0x80000000` | ❌ skip | ❌ skip |
| Pure string | `value_one` | ❌ `0x80000000` | ✅ `0.0`⁴ | ❌ skip | ⚠️✅ `0` | ❌ skip | ✅ `0.0` |
| Hex integer | `0x42` | ✅ `66`¹ | ✅ `0.0`² | ✅ `66` | ✅ `66` | ✅ `66.0` | ⚠️✅ `66.0` |
| Mixed string | `12.3four` | ✅ `12` | ✅ `12.3` | ✅ `12` | ✅ `12` | ✅ `12.3` | ✅ `12.3` |

¹ `GetPrivateProfileInt()` supports 0x prefix natively  
² `atof("0x42")` returns `0.0` - doesn't understand hex  
³ Truncates decimal part (strtol stops at decimal point)  
⁴ `atof()` returns 0.0 for non-numeric strings, but CLEO4 reports success (bug!)  
⚠️ - difference in compatibility mode behavior compared to CLEO4

---

## Key Differences

| Aspect | CLEO4 | CLEO5 (Modern) | CLEO5 (COMPAT) |
|--------|-------|----------------|----------------------|
| **Hex support (INT)** | ✅ Native via API | ✅ Manual 0x detection | ✅ Manual 0x detection |
| **Hex support (FLOAT)** | ❌ Returns 0.0 | ✅ Converts hex→float | ✅ Converts hex→float |
| **Invalid string (INT)** | Returns sentinel `0x80000000` | Skips param, preserves original | Returns `0x80000000` |
| **Invalid string (FLOAT)** | Returns 0.0 (false positive!) | Skips param, preserves original | Returns `0.0` (compat) |
| **Validation method** | Sentinel comparison | `end != str` check | Always succeeds if string read |
| **Output on failure** | Writes sentinel/0 | Skips output param | Writes CLEO4-compatible value |

---

## Notable Bugs/Quirks

| Issue | CLEO4 | CLEO5 |
|-------|-------|-------|
| **Float reads invalid string as success** | ⚠️ Yes - `atof()` returns 0.0, condition = true | ✅ Fixed - checks if parsing consumed chars |
| **Hex float parsing** | ⚠️ Broken - returns 0.0 | ✅ Fixed - explicit hex detection |
| **Value 0x80000000 ambiguity (INT)** | ⚠️ Can't distinguish from failure | ✅ Fixed - uses param skip for failures |
| **Preserved original on failure** | ❌ No - overwrites with sentinel | ✅ Yes - skips param (modern mode) |
