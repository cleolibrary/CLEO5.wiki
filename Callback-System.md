# CLEO 5.6 Callback System

The goal of the callback system is to provide a way for plugins to react on events produced by the game or the CLEO core, as well as override the default behavior when needed.

Callbacks have two distinct roles, each with its own callback ID:

- **Listeners** observe an event. They are all invoked and cannot influence the outcome. On `Before*` events they run before handlers; on `After*` events they run after handlers and receive the final result.
- **Handlers** act on an event. They form a chain that stops once one claims the event. On `Before*` events they run after listeners; on `After*` events they run before listeners.

## Naming convention

- Event names use `<Before|After><Event>` where the event is a past-participle phrase: `BeforeGameSaved`, `AfterMessageLogged`.
- `Before` / `After` describe when the callback runs relative to the event.
- Listener and handler share the same event name; the role is carried by `eListenerId` / `eHandlerId` enums.
- Every handler event has a paired listener (`BeforeScriptProcessed`: handler 7, listener 20; `BeforeOpcodeExecuted`: 8/21; `AfterOpcodeExecuted`: 9/22; `BeforeOpcodeStringParamRead`: 19/23).

## Before / After pairs

| Event | Before | ID | Role | After | ID | Role | Description |
|---|---|---:|---|---|---:|---|---|
| Game process | `BeforeGameProcessed` | 1 | listener | `AfterGameProcessed` | 14 | listener | Called once every frame before / after game logic processing. |
| Game save | `BeforeGameSaved` | 17 | listener | `AfterGameSaved` | 18 | listener | Game save is about to be written / has been written. `saveSlot` is 0-based. |
| Opcode execution | `BeforeOpcodeExecuted` | 8 | handler (+ listener 21) | `AfterOpcodeExecuted` | 9 | handler (+ listener 22) | Before: listeners then handlers; return other than `OR_NONE` to signal the opcode was handled in the callback. After: handlers then listeners; return other than `OR_NONE` to overwrite the original result; called even when Before handlers were skipped. |
| Script processing | `BeforeScriptProcessed` | 7 | handler (+ listener 20) | `AfterScriptProcessed` | 15 | listener | Before: listeners then handlers; return `true` to skip processing this script and stop calling further handlers. After: called for every processed script, even when Before handlers were skipped; suspended scripts are skipped. |

## Lifecycle pairs

| Lifecycle | Begin / Enter | ID | Role | End / Leave | ID | Role | Description |
|---|---|---:|---|---|---:|---|---|
| Game session | `AfterGameStarted` | 0 | listener | `BeforeGameEnded` | 2 | listener | Game session started (`saveSlot` is `(DWORD)-1` if not started from save) / game session ended. |
| Script lifetime | `AfterScriptRegistered` | 5 | listener | `BeforeScriptUnregistered` | 6 | listener | Registered: called after script creation. Unregistered: called before script deletion. |
| Script collection | `AfterScriptsLoaded` | 3 | listener | `AfterScriptsUnloaded` | 4 | listener | Loaded: scripts loaded. Unloaded: called after all scripts have been deleted; script pointers are no longer valid. |

## Single events

Single events have no Before/After counterpart.

| Event | ID | Role | Description |
|---|---:|---|---|
| `AfterConfigChanged` | 16 | listener | Configuration value updated. |
| `AfterMessageLogged` | 12 | listener | Log message emitted (`eLogLevel`, message text). |
| `AfterScriptTextDrawn` | 10 | listener | Script text draw callback; receives `bool beforeFade`. |
| `AfterWindowFocusChanged` | 13 | listener | Game main window focus changed; receives `bool active`. |
| `BeforeFramePresented` | 11 | listener | Called after the game rendered everything and before presenting the screen buffer. |
| `BeforeOpcodeStringParamRead` | 19 | handler (+ listener 23) | Return `true` if the callback read the text argument and advanced the script; `false` lets CLEO read it. Listener 23 runs before handler 19 and observes only the pre-read state. |

## Callback signatures

All callbacks use the `WINAPI` calling convention. Listener callbacks return `void`; handler callbacks return the event's result type.

| Event | Listener | Handler |
|---|---|---|
| `AfterGameStarted` | 0: `void WINAPI(DWORD saveSlot)` | — |
| `BeforeGameProcessed` | 1: `void WINAPI()` | — |
| `BeforeGameEnded` | 2: `void WINAPI()` | — |
| `AfterScriptsLoaded` | 3: `void WINAPI()` | — |
| `AfterScriptsUnloaded` | 4: `void WINAPI()` | — |
| `AfterScriptRegistered` | 5: `void WINAPI(CRunningScript* pScript)` | — |
| `BeforeScriptUnregistered` | 6: `void WINAPI(CRunningScript* pScript)` | — |
| `BeforeScriptProcessed` | 20: `void WINAPI(CRunningScript* pScript)` | 7: `bool WINAPI(CRunningScript* pScript)` |
| `BeforeOpcodeExecuted` | 21: `void WINAPI(CRunningScript* pScript, DWORD opcode)` | 8: `OpcodeResult WINAPI(CRunningScript* pScript, DWORD opcode)` |
| `AfterOpcodeExecuted` | 22: `void WINAPI(CRunningScript* pScript, DWORD opcode, OpcodeResult finalResult)` | 9: `OpcodeResult WINAPI(CRunningScript* pScript, DWORD opcode, OpcodeResult result)` |
| `AfterScriptTextDrawn` | 10: `void WINAPI(bool beforeFade)` | — |
| `BeforeFramePresented` | 11: `void WINAPI()` | — |
| `AfterMessageLogged` | 12: `void WINAPI(eLogLevel level, const char* msg)` | — |
| `AfterWindowFocusChanged` | 13: `void WINAPI(bool active)` | — |
| `AfterGameProcessed` | 14: `void WINAPI()` | — |
| `AfterScriptProcessed` | 15: `void WINAPI(CRunningScript* pScript)` | — |
| `AfterConfigChanged` | 16: `void WINAPI(const char* section, const char* key)` | — |
| `BeforeGameSaved` | 17: `void WINAPI(DWORD saveSlot)` | — |
| `AfterGameSaved` | 18: `void WINAPI(DWORD saveSlot)` | — |
| `BeforeOpcodeStringParamRead` | 23: `void WINAPI(CRunningScript* pScript, char* buff, int buffLen)` | 19: `bool WINAPI(CRunningScript* pScript, char* buff, int buffLen)` |

## Dispatch

Call sites invoke events through overloaded `CCallbackManager::Call(...)`. The callback ID type selects the overload and role:

```cpp
// Listener-only event: all listeners called, return ignored.
template <typename... Args>
void Call(eListenerId id, Args... args);

// Handled event: handlers until one claims, with paired listeners running before (Before*) or after (After*) handlers.
template <typename R, R Default, typename... Args>
R Call(eHandlerId id, Args... args);
```

```cpp
Callbacks.Call(eListenerId::AfterMessageLogged, level, msg);
Callbacks.Call(eListenerId::AfterGameStarted, saveSlot);

Callbacks.Call<bool, false>(eHandlerId::BeforeScriptProcessed, pScript);
Callbacks.Call<OpcodeResult, OR_NONE>(eHandlerId::BeforeOpcodeExecuted, thread, opcode);
```

`Call(eHandlerId, ...)` takes `eHandlerId` and automatically resolves the paired listener ID. Listener order depends on the event phase: for `Before*` events listeners run before handlers; for `After*` events handlers run before listeners. `R` is the event result type and `Default` is its not-handled value.

Manager steps for `Call(eHandlerId, ...)`:

1. Resolve the paired listener ID and the event phase.
2. For `Before*` events, invoke all listeners in registration order; ignore their return values.
3. Invoke handlers in registration order; stop at the first handler returning a handled value, and do not call later handlers.
4. For `After*` events, determine the effective final result and invoke all listeners in registration order with it, ignoring their return values. For `AfterOpcodeExecuted` this is the first handled override if any, otherwise the incoming `result`.
5. Return the handled value, or the default value if no handler claimed the event.

For `Call(eListenerId, ...)` the manager only invokes all listeners in registration order and returns `void`.

### Handler default values

| Event | Default | Handled |
|---|---|---|
| `BeforeScriptProcessed` | `false` | `true` = skip processing this script |
| `BeforeOpcodeExecuted` | `OR_NONE` | any other `OpcodeResult` |
| `AfterOpcodeExecuted` | `OR_NONE` | any other `OpcodeResult` overriding the result |
| `BeforeOpcodeStringParamRead` | `false` | `true` = callback read the text argument and advanced the script |

Handlers must return the event's default value when not handling it; any other return value claims the event and stops later handlers. For `AfterOpcodeExecuted`, handlers run first and the incoming `result` is provided for inspection only: returning it unchanged counts as handled and stops the chain, so handlers that do not override it must return `OR_NONE`. Listener 22 then runs and receives the effective final result: the first handled override, or the incoming `result` if no handler claimed the event.

## Contracts

**Listeners**
- Read-only with respect to script, game, and callback arguments.
- May update plugin-private state (logging, tracing, draw-state bookkeeping).
- On `Before*` events, must not assume the operation will run after it is notified: a later handler may claim the event (skip script processing / handle the opcode). On `After*` events, the final result has already been determined and is passed to the listener.
- Never used to return data or influence control flow.
- Must tolerate unbalanced event delivery: do not assume every `Before` has an `After` for a specific callback.

**Handlers**
- Own all mutation and control-flow decisions.
- Must not mutate script/game state when returning default.
- The first handled result wins; a losing handler is never invoked.
- Must tolerate unbalanced event delivery: do not assume every `Before` has an `After` for a specific callback.

## Registration and dispatch lifetime

- `CLEO_RegisterCallback` / `CLEO_UnregisterCallback` remain the underlying exported functions. The callback ID determines the queue and role.
- Duplicate registration of the same function for the same ID is ignored; removing a missing function is a no-op.
- Invalid IDs and null function pointers are rejected with a log trace.
- Registration/removal during an active dispatch is queued and applied when the outermost dispatch returns. Callbacks added during a dispatch miss that dispatch; removals take effect after it. A callback can safely unregister itself.
- Dispatch is nested-safe.

## Typed API wrappers

`CLEO.h` declares the numeric IDs, `eListenerId` / `eHandlerId` scoped enums, `eCallbackId`, and the unchanged exported functions. `CLEO_Utils.h` provides opt-in inline wrappers:

```cpp
namespace CLEO
{
    inline void RegisterListener(eListenerId id, void* func)
    {
        CLEO_RegisterCallback(static_cast<eCallbackId>(id), func);
    }

    inline void UnregisterListener(eListenerId id, void* func) { /* ... */ }

    inline void RegisterHandler(eHandlerId id, void* func)
    {
        CLEO_RegisterCallback(static_cast<eCallbackId>(id), func);
    }

    inline void UnregisterHandler(eHandlerId id, void* func) { /* ... */ }
}
```

Implications:

- `CLEO_RegisterCallback` / `CLEO_UnregisterCallback` are `extern "C"` exports and remain untouched; wrappers are header-only.
- Wrappers prevent listener/handler ID mismatches at compile time for C++ code using them.
- Callback function signatures are still unchecked because registration takes `void*`; role type safety applies to IDs only.
- The legacy raw export remains available and can bypass the wrappers.

## Ordering and priority

- Listeners run in registration order; all are called. On `Before*` events they run before handlers; on `After*` events they run after handlers and receive the final result.
- Handlers run in registration order; the first handled result wins.
- A future API may add handler priorities. Priority orders handlers only; listener ordering relative to handlers is determined by the event phase (`Before*` listeners before handlers, `After*` listeners after handlers) regardless of priority.

## Threading

Callback dispatch and registration are single-threaded by design. Registration/unregistration must not race a dispatch. Game event callbacks run on the game thread.

## Compatibility

- Existing numeric IDs and registration exports are unchanged.
- Notification callbacks remain all-called and unchanged.
- Breaking changes for old handler plugins:
  - `BeforeScriptProcessed` polarity is inverted relative to old `ScriptProcessBefore`: `true` now means "skip this script" and stops further handlers.
  - Handler chains stop at the first handled result.
  - `AfterOpcodeExecuted` no longer takes the maximum of all results; return `OR_NONE` for "no override". Returning the incoming result unchanged counts as handled and stops later handlers.
- New IDs are available starting with CLEO SDK **5.6.0**. Plugins needing listeners/handlers gate on `CLEO_GetVersion() >= CLEO_VER_5_6_0`; older CLEO uses legacy IDs.
