# :brain: STAMA - STATE MANAGER LIBRARY - V 1.0.0

StaMa keeps state in one place and updates whatever uses it. Signals hold values, Computors derive from them, Effects do the reacting. Nothing recomputes unless somebody reads it, and nothing has to be polled. No dependencies, one folder.

[details="What StaMa gives you"]
| Object | What it is |
|---|---|
| Signal | a value that knows who reads it |
| Computor | a Signal and an Effect fused: derives lazily, updates like a Signal |
| Effect | code that re-runs only when something it read really changed |
| Scope | lifetime owner: destroys everything it created at once |
[/details]

---

# :signal: Signal

```lua
local Coins = StaMa.Signal.new(0, nil, "Coins");

Coins:Get();            -- 0
Coins:Set(5);
Coins:GetPreviousValue(); -- 0
```

Setting the same value twice does nothing the second time, so pass an Equals Function as the second argument when `==` is not enough. `Set` also takes a function:

```lua
Coins:Set(function(Current)
	return Current + 1;
end);
```

---

# :brain: Computor

Reads other values and produces one of its own. It runs only when somebody reads it.

```lua
local Gems = StaMa.Signal.new(0, nil, "Gems");
local Total = StaMa.Computor.new(function()
	return Coins:Get() + Gems:Get();
end, "Total");

Total:Get(); -- 5
Gems:Set(4);
Total:Get(); -- 9, the Getter ran once
Total:Get(); -- 9, cached
```

---

# :zap: Effect

```lua
StaMa.Effect.new(function()
	Label.Text = "Coins: " .. Coins:Get();
end, "CoinsLabel");
```

It runs once when created and again only when a value it read really changed. If the Function returns another Function, that is treated as cleanup and runs before the next run or when the Effect is destroyed.

---

# :recycle: Scope

Every object owns a Scope, and anything created inside `Scope:Run` is destroyed with it.

```lua
local ScreenScope = StaMa.Scope.new("ScreenScope");
ScreenScope:Run(function()
	local LocalCoins = StaMa.Signal.new(0, nil, "LocalCoins");
	StaMa.Effect.new(function()
		Label.Text = "Coins: " .. LocalCoins:Get();
	end, "LabelEffect");
end);

ScreenScope:Unsubscribe(); -- Signal, Effect and their Scopes are gone
```

Group several writes when Effects read them:

```lua
StaMa.BatchRun(function()
	Coins:Set(0);
	Gems:Set(0);
end);
```

---

# :hammer: Where you'd use it

### A shop button that knows when you can afford it

```lua
local Coins = Player_Data.Coins; -- a Signal
local Price = StaMa.Signal.new(250, nil, "Price");

local Can_Afford = StaMa.Computor.new(function()
	return Coins:Get() >= Price:Get();
end, "Can_Afford");

StaMa.Effect.new(function()
	Buy_Button.Active = Can_Afford:Get();
	Buy_Button.Text = if Can_Afford:Get() then "Buy - 250 Coins" else "Not enough Coins";
end, "Buy_Button_State");
```

No refresh call anywhere: change the Coins or the Price and the button follows. A second button reading the same `Can_Afford` costs one comparison, not one recompute.

### A menu that cleans itself up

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

Menu_Scope:Unsubscribe(); -- the whole screen's state is gone
```

### Where it does not fit

One-off values that never change, per-frame numbers like camera position, and anything that must yield inside a getter or updater.

---

# :gear: Under the Hood

Every object keeps a `Version` that moves only when its value really changes. Before running, an Effect forces any dirty dependencies to recompute, then compares versions - so a change that ends up equal costs one comparison instead of a run. The flush drains its queue in a loop, so a write made inside an Effect is still handled in the same flush. Errors in getters and updaters are reported with the object name and run number and never stop the flush.

---

# :books: Documentation

Full API, tutorial and patch notes: https://github.com/PeteRTironpc/StaMa-Documentation

---

# :arrow_down: Get Version -> 1.0.0 here:

https://create.roblox.com/store/asset/112057775389454/StaMa-State-Manager-Library-ROBLOX

---

# :heart: Thanks

Made by @Tironpc.
