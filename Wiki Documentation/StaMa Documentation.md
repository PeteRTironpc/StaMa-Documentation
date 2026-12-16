# :scroll: StaMa Documentation

StaMa is a small, dependency-free reactive library for ROBLOX.
Everything is a node in one dependency graph: values that know who reads them, effects that re-run only when something they read really changed, and lazy derived values in between.

The module lives at `ReplicatedStorage.Shared.Shared_Modules.StaMa`.

```lua
local StaMa = require(ReplicatedStorage.Shared.Shared_Modules.StaMa);
```

## ----------------

# :brain: The Object Model

Every object has two sides:

- **Reader side** - `Dependencies`: what it read during its last run.
- **Source side** - `Subscribers`: who is waiting on it.

| Object | Has a value | Reads dependencies | Notifies subscribers |
|---|---|---|---|
| Signal | Yes, set by hand | No | Yes, on Set |
| Computor | Yes, derived lazily | Yes | Yes |
| Effect | No | Yes | No |
| Scope | No | No | No |

## ----------------

# :signal: Signal

> # Signal.new(InitialValue: any, EqualsFunction: ((any, any) -> boolean)?, Name: string?)

Creates a reactive value.

```lua
local Coins = StaMa.Signal.new(0, nil, "Coins");
```

## ----------------

> # Signal:Get(): any

Returns the value.
If called inside an Effect or a Computor, the caller subscribes and will be updated when the value changes.

```lua
print(Coins:Get());
```

## ----------------

> # Signal:Peek(): any

Returns the value without subscribing anyone.

## ----------------

> # Signal:GetPreviousValue(): any

Returns the value the Signal had before its last change.

## ----------------

> # Signal:Set(NewValue: any): ()

Sets a new value.
If `NewValue` is a Function, the new value is what it returns for the current value.
The `EqualsFunction` (or `==`) decides whether anything changed.

```lua
Coins:Set(5);
Coins:Set(function(Current)
	return Current + 1;
end);
```

## ----------------

> # Signal:Destroy(): ()

Drops every Subscriber, clears its Scope and removes it from the Debug list.
A destroyed Signal ignores further `Set` calls.

## ----------------

# :zap: Effect

> # Effect.new(UpdaterFunction: () -> (() -> ()), Name: string?, Config: EffectConfig?)

Runs the Function immediately, and again whenever something it read really changed.

```lua
StaMa.Effect.new(function()
	Label.Text = "Coins: " .. Coins:Get();
end, "CoinsLabel");
```

`Config`:

| Key | Meaning |
|---|---|
| `NeverUnsubscribe` | Never drop old subscriptions between runs (unless `:Unsubscribe()` is called). |

## ----------------

> # Effect:ScheduleForRun(): ()

Queues the Effect once and starts a flush.
Called by the Signals and Computors it depends on - you rarely call it yourself.

## ----------------

> # Effect:Run(): ()

The Effect's turn in a flush.
It compares its dependencies' versions, skips itself if nothing changed, otherwise unsubscribes, runs the previous Cleanup, runs `UpdaterFunction` and records the new versions.

If the Updater returns a Function, it is kept as the Effect's `Cleanup` and runs on the next run, on `Unsubscribe` or on `Destroy`.

## ----------------

> # Effect:Unsubscribe(): ()

Stops the Effect for good: runs its Cleanup, detaches its dependencies and leaves the queue.

## ----------------

> # Effect:Destroy(): ()

`Unsubscribe` plus Scope teardown and removal from the Debug list.

## ----------------

# :brain: Computor

A Signal and an Effect fused into one object.
As an Effect it reads its dependencies inside `GetterFunction`; as a Signal it exposes `Value`, `PreviousValue`, `Subscribers` and `Version` to whatever reads it.

> # Computor.new(GetterFunction: () -> any, Name: string?, EqualsFunction: ((any, any) -> boolean)?)

```lua
local Total = StaMa.Computor.new(function()
	return Coins:Get() + Gems:Get();
end, "Total");
```

Nothing runs at creation.

## ----------------

> # Computor:Get(): any

Returns the value.
If a dependency changed since the last read, the Getter runs first.
Reading it also subscribes the caller, exactly like a Signal.

## ----------------

> # Computor:Peek(): any

Reads without subscribing the caller.
A dirty Computor still recomputes first, so the value is never stale.

## ----------------

> # Computor:GetPreviousValue(): any

The value before the last change.

## ----------------

> # Computor:ScheduleForRun(): ()

Marks the Computor dirty and passes the message to its Subscribers.
It never runs the Getter - that only happens on a read.

## ----------------

> # Computor:Unsubscribe(): ()

Detaches the Computor from its dependencies and its Subscribers from it.

## ----------------

> # Computor:Destroy(): ()

`Unsubscribe` plus Scope teardown and removal from the Debug list.

## ----------------

# :recycle: Scope

Owns the lifetime of other objects.
Every Signal, Effect and Computor creates one for its own cleanup.

> # Scope.new(Name: string?)

## ----------------

> # Scope:AddUnsubscriber(UnsubscriberFunction: () -> ()): ()

Adds a Function to run on `Unsubscribe`.
If the Scope is already unsubscribed, the Function runs immediately.

## ----------------

> # Scope:Run(Function: (() -> (() -> ()))?): ()

Sets itself as the current Scope and runs the Function.
Every object created inside registers its `Destroy` here, so one call tears the system down.
A returned Function is added as an unsubscriber.

```lua
local ScreenScope = StaMa.Scope.new("ScreenScope");
ScreenScope:Run(function()
	local Coins = StaMa.Signal.new(0, nil, "Coins");
	StaMa.Effect.new(function()
		Label.Text = "Coins: " .. Coins:Get();
	end, "CoinsLabel");
end);
-- later
ScreenScope:Unsubscribe();
```

## ----------------

> # Scope:Unsubscribe(): ()

Runs every registered Function and clears the list.
Idempotent.

## ----------------

> # Scope:Destroy(): ()

`Unsubscribe` plus removal from the Debug list.

## ----------------

# :package: The StaMa Table

> # StaMa.BatchRun(Function: () -> ()): ()

Several writes, one flush.
Use it when a Function changes many values that Effects read.

```lua
StaMa.BatchRun(function()
	Coins:Set(0);
	Gems:Set(0);
end);
```

## ----------------

> # StaMa.RunUntracked(Function: () -> any): any

Runs the Function with no subscriber, so its reads subscribe nothing.
Returns the Function's result.

## ----------------

> # StaMa.GetDebugSnapshot(): string

A text listing of every live object:

```
[Signal] Coins = 5  (1 Subscriber)
[Computor] Total = 10  Runs# = 2  (1 Subscriber) depends on: Coins, Gems
[Effect] TotalLabel  Runs# = 2 depends on: Total
[Scope] Total_Scope  unsubscribers = 0  unsubscribed = false
```

## ----------------

# :gear: How It Works

1. `Set` changes the value, bumps its `Version` and tells every Subscriber to schedule.
2. A Computor marks itself `Dirty` and forwards the message.
3. An Effect queues itself once and starts a flush.
4. The flush drains the queue: each Effect forces dirty dependencies to recompute, compares versions, and only runs if something really changed.

**Dirty** means "may have changed - recompute before deciding".
**Version** means "did change" - it only grows, and it moves only when the value actually changes.
