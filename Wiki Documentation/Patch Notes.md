# :scroll: StaMa Patch Notes

<details>
<summary>What changed at a glance</summary>

| Version | Date | Summary |
|---|---|---|
| 1.0.0 | 2026-12-16 | First release |

</details>

## ----------------

# V 1.0.0

**First public release of StaMa - a state manager for ROBLOX.**

<details>
<summary>New Features</summary>

- `Signal` - values with equality, `Get`, `Peek`, `GetPreviousValue`, `Set` and `Destroy`.
- `Computor` - lazy derived values: a Signal and an Effect fused into one object.
- `Effect` - re-runs only when a dependency really changed, with cleanup functions.
- `Scope` - lifetime ownership; every object owns one and `Scope:Run` destroys a whole system at once.
- `BatchRun` - several writes, one flush.
- `RunUntracked` - read values without subscribing anything.
- `GetDebugSnapshot` - every live Signal, Computor, Effect and Scope in one text listing.

</details>

<details>
<summary>How it works</summary>

- Changes only mark nodes dirty; values are computed when read.
- Each node has a `Version` that moves only when its value actually changes, so Effects skip work that would change nothing.
- The flush drains its queue in a loop, so writes made inside Effects are still processed.
- Errors in getters and updaters are reported with the object name and run number instead of breaking the flush.

</details>

<details>
<summary>Under the Hood</summary>

- Weak debug registries - unreachable objects stop being tracked on their own.
- One tracked-run implementation shared by Effect and Computor.
- Circular Computor dependencies warn and return the last value instead of hanging.
- The loop guard caps every Effect at 100 runs per flush.
- Public API follows the standard ROBLOX style: PascalCase, no underscores.

</details>

<details>
<summary>Known Limits</summary>

- Everything assumes the main thread - getters must not yield.
- No scheduler, priorities or async.
- Destroy is explicit: nothing destroys itself.

</details>

# Get Version -> 1.0.0 here:

https://create.roblox.com/store/asset/112057775389454/StaMa-State-Manager-Library-ROBLOX

Or from this repository: [StaMa.rbxm](StaMa.rbxm)
