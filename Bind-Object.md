> Documentation written for Keybinds version: [v1.3.4](https://github.com/Silverfeelin/Starbound-Keybinds/releases)

The `Bind.create` function returns a bind object, that you can manipulate with the functions described below.
```lua
-- Create a bind
local bind = Bind.create(args, f, repeatable)

-- Set new input options.
bind:change(newArgs, f, repeatable)

-- Set repeatable to true. Nil values are ignored; the old values will be kept.
bind:change(nil, nil, true)

-- Swap the functions of both binds. Input options and repeatable remain untouched.
bind:swap(otherBind)

-- Unbind. The bind can no longer activate.
bind:unbind()

-- Rebind. The bind can activate again.
bind:rebind()

-- Checks if the bind can activate.
local active = bind:isActive()