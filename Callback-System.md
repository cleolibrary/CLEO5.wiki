# CLEO 5.6 Callback System

## Purpose

Callbacks have two distinct roles, each with its own callback ID:

- **Listeners** observe an event. They run first, are all invoked, and cannot influence the outcome.
- **Handlers** act on an event. They run after listeners and stop the chain once one claims the event.

A listener ID only dispatches listeners; a handler ID only dispatches handlers.

## Naming convention

- Event names use `<Before|After><Event>` where the event is a past-participle phrase: `BeforeGameSaved`, `AfterMessageLogged`.
- `Before` / `After` describe when the callback runs relative to the event.
- Listener and handler share the same event name; the role is carried by `eListenerId` / `eHandlerId` enums.

## Before / After pairs

| Event | Before | ID | Role | After | ID | Role | Description |
|---|---|---:|---|---|---:|---|---|
| Game process | `BeforeGameProcessed` | 1 | listener | `AfterGameProcessed` | 14 | listener | Called once every frame before / after game logic processing. |
| Game save | `BeforeGameSaved` | 17 | listener | `AfterGameSaved` | 18 | listener | Game save is about to be written / has been written. `saveSlot` is 0-based. |
| Opcode execution | `BeforeOpcodeExecuted` | 8 | handler (+ listener 21) | `AfterOpcodeExecuted` | 9 | handler (+ listener 22) | Before: return other than `OR_NONE` to signal the opcode was handled in the callback. After: return other than `OR_NONE` to overwrite the original result; called even when Before handlers were skipped. |
| Script processing | `BeforeScriptProcessed` | 7 | handler (+ listener 20) | `AfterScriptProcessed` | 15 | listener | Before: return `true` to skip processing this script and stop calling further handlers. After: called for every script, even when Before handlers were skipped. |

## Lifecycle pairs

| Lifecycle | Begin / Enter | ID | Role | End / Leave | ID | Role | Description |
|---|---|---:|---|---|---:|---|---|
| Game session | `AfterGameStarted` | 0 | listener | `BeforeGameEnded` | 2 | listener | Game session started (`saveSlot` = `-1` if not started from save) / game session ended. |
| Script lifetime | `AfterScriptRegistered` | 5 | listener | `BeforeScriptUnregistered` | 6 | listener | Registered: called after script creation. Unregistered: called before script deletion. |
| Script collection | `AfterScriptsLoaded` | 3 | listener | `AfterScriptsUnloaded` | 4 | listener | Loaded: scripts loaded. Unloaded: called after all scripts have been deleted; script pointers are no longer valid. |

## Single events

| Event | ID | Role | Description |
|---|---:|---|---|
| `AfterConfigChanged` | 16 | listener | Configuration value updated. |
| `AfterMessageLogged` | 12 | listener | Log message emitted (`eLogLevel`, message text). |
| `AfterScriptTextDrawn` | 10 | listener | Script text draw callback; receives `bool beforeFade`. |
| `AfterWindowFocusChanged` | 13 | listener | Game main window focus changed; receives `bool active`. |
| `BeforeFramePresented` | 11 | listener | Called after the game rendered everything and before presenting the screen buffer. |
| `BeforeOpcodeStringParamRead` | 19 | handler (+ listener 23) | Return `true` if the callback read the text argument and advanced the script; `false` lets CLEO read it. |

## Dispatch

Call sites invoke events through overloaded `CCallbackManager::Call(...)`. The callback ID type selects the overload and role:

```cpp
// Listener-only event: all listeners called, return ignored.
template <typename... Args>
void Call(eListenerId id, Args... args);

// Handled event: paired listeners first, then handlers until one claims.
template <typename R, R Default, typename... Args>
R Call(eHandlerId id, Args... args);
```

```cpp
Callbacks.Call(eListenerId::AfterMessageLogged, level, msg);
Callbacks.Call(eListenerId::AfterGameStarted, saveSlot);

Callbacks.Call<bool, false>(eHandlerId::BeforeScriptProcessed, pScript);
Callbacks.Call<OpcodeResult, OR_NONE>(eHandlerId::BeforeOpcodeExecuted, thread, opcode);
```

`Call(eHandlerId, ...)` takes `eHandlerId` and automatically resolves the paired listener ID: listeners run first, then handlers until one claims. `R` is the event result type and `Default` is its not-handled value.

Manager steps for `Call(eHandlerId, ...)`:

1. Resolve the paired listener ID for the handler ID.
2. Invoke all listeners in registration order; ignore their return values.
3. Invoke handlers in registration order.
4. Stop at the first handler returning a handled value; later handlers are not called.
5. Return the handled value, or the default value if no handler claimed the event.

For `Call(eListenerId, ...)` the manager only performs step 2 and returns `void`.

### Handler default values

| Event | Default | Handled |
|---|---|---|
| `BeforeScriptProcessed` | `false` | `true` = skip processing this script |
| `BeforeOpcodeExecuted` | `OR_NONE` | any other `OpcodeResult` |
| `AfterOpcodeExecuted` | `OR_NONE` | any other `OpcodeResult` overriding the result |
| `BeforeOpcodeStringParamRead` | `false` | `true` = callback read the text argument and advanced the script |

Handlers must return the event's default value when not handling it; any other return value claims the event and stops later handlers. For `AfterOpcodeExecuted`, the incoming `result` is provided for inspection only: returning it unchanged counts as handled and stops the chain, so handlers that do not override it must return `OR_NONE`.

## Contracts

**Listeners**
- Read-only with respect to script, game, and callback arguments.
- May update plugin-private state (logging, tracing, draw-state bookkeeping).
- Must not assume the operation will run after it is notified: a later handler may claim the event (skip script processing / handle the opcode).
- Never used to return data or influence control flow.
- Must tolerate unbalanced event delivery: do not assume every `Before` has an `After` for a specific callback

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

- Listeners run in registration order; all are called.
- Handlers run in registration order; the first handled result wins.
- A future API may add handler priorities. Priority orders handlers only; listeners always run before handlers regardless of priority.

## Threading

Callback dispatch and registration are single-threaded by design. Registration/unregistration must not race a dispatch. Game event callbacks run on the game thread; `Log` callbacks run on whichever thread calls `CLEO_Log`.

## Compatibility

- Existing numeric IDs and registration exports are unchanged.
- Notification callbacks remain all-called and unchanged.
- Breaking changes for old handler plugins:
  - `BeforeScriptProcessed` polarity is inverted relative to old `ScriptProcessBefore`: `true` now means "skip this script" and stops further handlers.
  - Handler chains stop at the first handled result.
  - `AfterOpcodeExecuted` no longer takes the maximum of all results; return `OR_NONE` for "no override".
- New IDs are available starting with CLEO SDK **5.6.0**. Plugins needing listeners/handlers gate on `CLEO_GetVersion() >= CLEO_VER_5_6_0`; older CLEO uses legacy IDs.
