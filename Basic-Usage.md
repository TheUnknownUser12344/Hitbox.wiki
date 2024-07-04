# Player Detection

To start you want to create a new hitbox.

```luau
local HitTracker = require(Path/To/HitTracker)

local Parts = {workspace.Part1, workspace.Part2}

-- Parts will act as your hitbox

local hitbox = HitTracker.new(Parts)

```

Then you will set your signals and activate it.

```luau
-- Set Signals

hitbox.PlayerEntered:Connect(function(Character, PartThatWasHit)
    print(`Hit Character {Character} and` .. ` {PartThatWasHit}`)
end)

Hitbox:Enable(5) -- Activate The Hitbox For 5 Seconds

```

Done! Its that simple now you can easily create advanced systems just like that.