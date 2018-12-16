> Documentation written for Keybinds version: [v1.3.4](https://github.com/Silverfeelin/Starbound-Keybinds/releases)

The below list of options can be used when creating binds. See [[Usage]].

> The descriptions are based on the default keyboard configuration of the game.

| Key | Type | Description |
| --- | ---- | ----------- |
| `up` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding <kbd>w</kbd>. |
| `left` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding <kbd>a</kbd>. |
| `down` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding <kbd>s</kbd>. |
| `right` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding <kbd>d</kbd>. |
| `primaryFire` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding down the left mouse button. |
| `altFire` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding down the right mouse button. |
| `shift` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding down <kbd>shift</kbd>. |
| `onGround` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while standing on the ground. |
| `running` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while actively running. |
| `walking` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while actively walking (running while holding <kbd>shift</kbd>). |
| `jumping` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding <kbd>space</kbd>. |
| `facingDirection` | [float](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#float) | `-1` while facing left. `1` while facing right. |
| `liquidPercentage` | [float](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#float) | Value between `0` and `1`, indicating what percentage of your hitbox is submerged. |
| `position` | [vec2](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#vec2) | World position of your character in blocks. |
| `aimPosition` | [vec2](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#vec2) | Position of your cursor on the world, in blocks.
| `aimRelative` | [vec2](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#vec2) | `aimPosition` relative to `position`. |
| `specialOne` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding the first tech action key (`PlayerTechAction1`). |
| `specialTwo` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding the second tech action key (`PlayerTechAction2`). |
| `specialThree` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | True while holding the third tech action key (`PlayerTechAction3`). |

### Special Options

These keywords have a special meaning. They should be combined with other options.

| Key | Type | Description |
| --- | ---- | ----------- |
| `all` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | If set, the bind can only reactivate when all input options no longer match.<br>An example: `"all up down"` will only fire when `up` and `down` have both been pressed like usual. The bind can only fire again if both `up` and `down` have been released. Normally, the bind can fire again even if only one key has been released. |
| `only` | [boolean](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#boolean) | With this value set, all omitted **key** options will be set to false. Options such as `onGround`, `running` or `facingDirection` are unaffected, as these options can not be pressed or released.<br>An example: `"only primaryFire up"` will be interpreted as `primaryFire=true up=true altFire=false left=false` et cetera.|
| `aimOffset` | [vec2](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#vec2) | Value indicating how far `position`, `aimPosition` and `aimRelative` may be off. Defaults to `2,2`.<br>An example:  `"aimRelative=20,25 aimOffset=2,10"`. Valid: `aimRelative` between `(18,15)` and `(22,35)`. |
| `time` | [float](https://github.com/Silverfeelin/Starbound-Keybinds/wiki/Value-Types#float) | Value indicating how long the other input options should match before running the function.<br>With `repeatable` set, the bind function will still fire every update as long as the bind is active. |
