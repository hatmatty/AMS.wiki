# AET Middleware

## Purpose

Want to have breakable doors, a banner system that modifies your damage, or a safe zone where no damage can be done? AET Middleware can help you accomplish this without you having to edit a single line of AET code, you only need to interface with it!


## How

You simply need to require the Add Middleware function from the location of the middleware and pass in your function to be called. That's it!

`@example 1 - breakable parts`
```lua
local AddHitMiddleware = require(game:GetService("ServerScriptService").server.components.Weapon).AddHitMiddleware

AddHitMiddleware(function(stop, weapon, hit, debounce) 
    if (hit.GetAttribute("Breakable") then
        print(weapon.Player.Name .. " broke a breakable part!")
        hit.Destroy()
    end
end)
```

`@example 2 - safe zone`
```lua
local SafeZone = Instance.new("BasePart")
SafeZone.Parent = Workspace
SafeZone.Position = Vector3.new(0,0,0)

local AddDamageMiddleware = require(game:GetService("ServerScriptService").server.components.Weapon).AddDamageMiddleware

AddDamageMiddleware(function(stop, weapon, Player) 
    if ((Player.Character.HumanoidRootPart.Position-SafeZone.Position).Magnitude < 30) then -- the player is within 30 studs of the safezone part
        stop() -- stopping here will ensure that the player does not get damaged
    end
end)
```

## Remarks

Every middleware has a "stop" argument as its first parameter, if you call this function it will stop running the middleware and any other middlewares aswell as stopping the main area where the middleware was called from running. For instance, if you call stop() within a AddHitMiddleware, then the weapon script will stop at that point and will not do any damage to the hit instance if it's a player.

Also many of the game's components are built ontop of these middlewares. The BlockedMiddleware for instance, actually uses the HitMiddleware, making the sword decoupled from the shield. The game's particle effects, sound effects, and stun system also come from adding middleware functionality throughout the code.
