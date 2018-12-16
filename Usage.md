> Documentation written for Keybinds version: [v1.3.4](https://github.com/Silverfeelin/Starbound-Keybinds/releases)

**Steps**

1. At the top of your script, require the `keybinds.lua` script.
    * Example: `require "/scripts/myMod/keybinds.lua"`
2. Create your binds.

## Creating Binds

To create a keybind, use the below function anywhere in your script. You'll most likely want to do this in the `init` function.  

**Basic**  
Bind.create([syntax](#syntax), [func](#function))  

**Advanced**  
local [bind](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Bind-Object) = Bind.create([syntax](#syntax), [func](#function), [repeatable](#repeatable-optional), [disabled](#disabled-optional))

---

### `syntax`
Default syntax for one option: `key=value`.

* Options are separated by a space.  
  `"specialOne down"`
* Keys and values are separated by `=`.  
  `"specialOne=true down=true up=false"`
* The value is optional. Values default to `true`.  
  `"specialOne"` = `"specialOne=true"`
* Keys are case-insensitive.  
  `"Specialone"`

[View all supported options.](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Options)

### `func`

When all options match, this function will fire. The first argument to this function is the [bind object](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Bind-Object).

``` lua
function myFunction() sb.logInfo("You pressed the F key!") end
Bind.create("specialOne", myFunction)
Bind.create("specialTwo", function() sb.logInfo("You pressed the G key!") end)
Bind.create("up down", function(bind)
  sb.logInfo("You pressed up and down for the first time!")
  bind:unbind()
end)
```

### `repeatable` <sup>(optional)<sup>
This value indicates whether the keybind should activate only once (`false`), or every game tick as long as the current game input matches the arguments of the keybind (`true`). Defaults to `false`.

### `disabled` <sup>(optional)<sup>
If `true`, the created bind can not activate until `bind:rebind()` is called.
