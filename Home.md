Welcome to the Keybinds wiki! Please see the navigation bar on the side.


---

Keybinds is a library that targets simplifying the binding of input to functions in tech scripts.

Write:

```lua
require "/scripts/keybinds.lua"

function init()
  Bind.create("up down specialOne", toggleNoclip)
  Bind.create("up=false down=false specialOne", toggleSit)
end
```

Instead of:

```lua
local firedNoclip, firedSit = false, false

function update(args)
  if args.moves.up and args.moves.down and args.moves.special1 then
    if not firedNoclip then
      firedNoclip = true
      toggleNoclip()
    end
  else
    firedNoclip = false
  end

  if not args.moves.up and not args.moves.down and args.moves.special1 then
    if not firedSit then
      firedSit = true
      toggleSit()
    end
  else
    firedSit = false
  end
end
```
