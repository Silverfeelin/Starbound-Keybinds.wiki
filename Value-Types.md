> Documentation written for Keybinds version: [v1.3.4](https://github.com/Silverfeelin/Starbound-Keybinds/releases)

## Boolean

`true` or `false`. `true` may be omitted as it is the default value.

```lua
Bind.create("down=true up=false specialOne", myFunction)
```


## Float

Any positive or negative number. Decimals are allowed, but may not work in certain input options.

```lua
Bind.create("facingDirection=1", myFunction)
```

## Vec2

Two [floats](#float), separated with a comma.

```lua
Bind.create("position=100,200 aimOffset=10,10", myFunction)
```