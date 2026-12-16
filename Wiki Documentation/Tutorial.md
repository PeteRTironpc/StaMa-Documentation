# :scroll: StaMa Tutorial

This tutorial will teach you the basics to knowing how a state manager library works.

## ----------------

# :one: Install

Install `StaMa` and require it.

```lua
local StaMa = require(...);
```

## ----------------

# :two: Your First Signal

A Signal is a value that knows who reads it.

```lua
local Coins = StaMa.Signal.new(0, nil, "Coins");

print(Coins:Get()); -- 0
Coins:Set(5);
print(Coins:Get()); -- 5
print(Coins:GetPreviousValue()); -- 0
```

## ----------------

# :three: Your First Effect

An Effect re-runs only when something it read really changed.

```lua
StaMa.Effect.new(function()
	print("Coins:", Coins:Get());
end, "CoinsPrinter");

Coins:Set(6); -- prints once
Coins:Set(6); -- prints nothing: the value did not change
```

## ----------------

# :four: Derive With a Computor

A Computor reads other values and produces one of its own - lazily.

```lua
local Gems = StaMa.Signal.new(0, nil, "Gems");
local Total = StaMa.Computor.new(function()
	return Coins:Get() + Gems:Get();
end, "Total");

print(Total:Get()); -- 6
Gems:Set(4);
print(Total:Get()); -- 10  (the Getter ran once)
print(Total:Get()); -- 10  (cached)
```

## ----------------
# :five: Wire a Button

```lua
local Button = Main.AddCoin;

Button.Activated:Connect(function()
	Coins:Set(function(Current)
		return Current + 1;
	end);
end);
```

## ----------------

# :six: Own the Lifetime

Anything created inside `Scope:Run` is destroyed with the Scope.

```lua
local ScreenScope = StaMa.Scope.new("ScreenScope");

ScreenScope:Run(function()
	local LocalCoins = StaMa.Signal.new(0, nil, "LocalCoins");
	StaMa.Effect.new(function()
		Label.Text = "Coins: " .. LocalCoins:Get();
	end, "LabelEffect");
end);

-- later: destroys the Signal, the Effect and their Scopes
ScreenScope:Destroy();
```

## ----------------

# :seven: Batch Your Writes

```lua
StaMa.BatchRun(function()
	Coins:Set(0);
	Gems:Set(0);
end);
```
Effects run once, after both writes.

## ----------------

# :eight: Debug

```lua
print(StaMa.GetDebugSnapshot());
```

```
[Signal] Coins = 0  (1 Subscriber)
[Computor] Total = 0  Runs# = 3  (1 Subscriber) depends on: Coins, Gems
[Effect] LabelEffect  Runs# = 3 depends on: Total
[Scope] ScreenScope  unsubscribers = 0  unsubscribed = false
```

## ----------------

# :hammer: A Real Example

A shop button, start to finish.

```lua
local Coins = Player_Data.Coins; -- a Signal somewhere in your game
local Price = StaMa.Signal.new(250, nil, "Price");

local Can_Afford = StaMa.Computor.new(function()
	return Coins:Get() >= Price:Get();
end, "Can_Afford");

StaMa.Effect.new(function()
	Buy_Button.Text = if Can_Afford:Get() then "Buy - 250 Coins" else "Not enough Coins";
end, "Buy_Button_State");
```

Run it once - the button starts correct. Earn coins, change the price, or reset the player: the button updates itself, because it only ever reads `Can_Afford`.

The same `Can_Afford` can feed a second button, a tooltip or a sound. Each reader adds one comparison, not one recompute.
This module is used for when you update values lots of times and you have lots of places who reads off those values, and changes properties depending on the new changes;

# :nine: Rules To Remember

- Getters and updaters should be pure - do not write to a Signal you read inside them.
- `Destroy` is explicit - nothing destroys itself.
- `Peek` reads without subscribing (a Computor still recomputes).
- One flush at a time - writes inside an Effect are picked up by the same flush.
