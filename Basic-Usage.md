# Player Detection

To start you want to create a new hitbox.

```luau
local HitTracker = require(_Path//To//HitTracker_)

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
___________________________________________________________________________

# Repeat

Making the hitbox repeat is very simple!

First Define The Completed Signal.

```luau
hitbox.Completed:Connect(function()

end)
```

Inside the signal all you got to do is enable the hitbox.

```luau
hitbox.Completed:Connect(function()
   hitbox:Enable(5)
end)
```

To initiate it, call Enable Again

```luau
hitbox:Enable(5)
```

Now you have a repeating hitbox!

Full Code:

```luau
hitbox.Completed:Connect(function()
   hitbox:Enable(5)
end)

hitbox:Enable(5)
```