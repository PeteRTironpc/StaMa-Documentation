# :scroll: StaMa Documentation

StaMa is a state manager for ROBLOX. You keep state in Signals, derive from it with Computors, and let Effects react when something they use actually changed. One folder of Luau, no dependencies.

The module lives at `ReplicatedStorage.Shared.Shared_Modules.StaMa`.

Or get the model from the Creator Store: https://create.roblox.com/store/asset/112057775389454/StaMa-State-Manager-Library-ROBLOX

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

# 🚦 Signal

> # Signal.new(InitialValue: any, EqualsFunction: ((any, any) -> boolean)?, Name: string?)

Creates a value other code can watch.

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
The `EqualsFunction` (or `==`) decides whether anything changes based on it's returned boolean.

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

Stops the Effect: runs its Cleanup, detaches its dependencies and leaves the queue. The object stays alive - use `Destroy` to remove it completely.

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

Detaches the Computor from its dependencies and its Subscribers from it. The object stays alive - use `Destroy` to remove it completely.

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
ScreenScope:Destroy();
```

## ----------------

> # Scope:Unsubscribe(): ()

Runs every registered Function and clears the list.
Idempotent. The Scope stays in the Debug list - `Destroy` removes it.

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

# :hammer: Where to Use It

### A shop button that knows when you can afford it

```lua
local Coins = Player_Data.Coins; -- a Signal
local Price = StaMa.Signal.new(250, nil, "Price");

local Can_Afford = StaMa.Computor.new(function()
	return Coins:Get() >= Price:Get();
end, "Can_Afford");

StaMa.Effect.new(function()
	Buy_Button.Text = if Can_Afford:Get() then "Buy - 250 Coins" else "Not enough Coins";
end, "Buy_Button_State");
```

The button never needs a refresh call: change the price or the Coins and it follows. Five buttons can read the same `Can_Afford` - each costs a comparison, not a recompute.

### A quest tracker

```lua
local Quest_Progress = StaMa.Signal.new(0, nil, "Quest_Progress");
local Quest_Goal = 10;

StaMa.Effect.new(function()
	Quest_Label.Text = "Collect " .. Quest_Progress:Get() .. " / " .. Quest_Goal;
end, "Quest_Label");
```

### A menu screen that cleans itself up

```lua
local Menu_Scope = StaMa.Scope.new("Menu_Scope");
Menu_Scope:Run(function()
	local Selected_Tab = StaMa.Signal.new("Pets", nil, "Selected_Tab");
	StaMa.Effect.new(function()
		for _, Tab in Tabs do
			Tab.Visible = Tab.Name == Selected_Tab:Get();
		end;
	end, "Tab_Switcher");
end);

-- when the menu closes: every Signal, Effect and Scope inside is gone
Menu_Scope:Destroy();
```

### When not to use it

- One-off values that never change - a plain variable is enough.
- Per-frame numbers like camera position or velocity - the graph costs more than reading them.
- Anything that must yield inside a getter or updater - the flush assumes the main thread.

## ----------------

# :gear: How It Works

1. `Set` changes the value, bumps its `Version` and tells every Subscriber to schedule.
2. A Computor marks itself `Dirty` and forwards the message.
3. An Effect queues itself once and starts a flush.
4. The flush drains the queue: each Effect forces dirty dependencies to recompute, compares versions, and only runs if something really changed.

**Dirty** means "may have changed - recompute before deciding".
**Version** means "did change" - it only grows, and it moves only when the value actually changes.
