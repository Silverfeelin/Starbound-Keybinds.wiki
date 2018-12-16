The below list of options can be used when creating binds. See [[Usage]].

> The descriptions are based on the default keyboard configuration of the game.

| Key | Type | Description |
| --- | ---- | ----------- |
| `up` | [boolean](#boolean) | True while holding <kbd>w</kbd>. |
| `left` | [boolean](#boolean) | True while holding <kbd>a</kbd>. |
| `down` | [boolean](#boolean) | True while holding <kbd>s</kbd>. |
| `right` | [boolean](#boolean) | True while holding <kbd>d</kbd>. |
| `primaryFire` | [boolean](#boolean) | True while holding down the left mouse button. |
| `altFire` | [boolean](#boolean) | True while holding down the right mouse button. |
| `shift` | [boolean](#boolean) | True while holding down <kbd>shift</kbd>. |
| `onGround` | [boolean](#boolean) | True while standing on the ground. |
| `running` | [boolean](#boolean) | True while actively running. |
| `walking` | [boolean](#boolean) | True while actively walking (running while holding <kbd>shift</kbd>). |
| `jumping` | [boolean](#boolean) | True while holding <kbd>space</kbd>. |
| `facingDirection` | [float](#float) | `-1` while facing left. `1` while facing right. |
| `liquidPercentage` | [float](#float) | Value between `0` and `1`, indicating what percentage of your hitbox is submerged. |
| `position` | [vec2](#vec2) | World position of your character in blocks. |
| `aimPosition` | [vec2](#vec2) | Position of your cursor on the world, in blocks.
| `aimRelative` | [vec2](#vec2) | `aimPosition` relative to `position`. |
| `specialOne` | [boolean](#boolean) | True while holding the first tech action key (`PlayerTechAction1`). |
| `specialTwo` | [boolean](#boolean) | True while holding the second tech action key (`PlayerTechAction2`). |
| `specialThree` | [boolean](#boolean) | True while holding the third tech action key (`PlayerTechAction3`). |

### Special Options

These keywords have a special meaning. They should be combined with other options.

| Key | Type | Description |
| --- | ---- | ----------- |
| `all` | [boolean](#boolean) | If set, the bind can only reactivate when all input options no longer match.<br>An example: `"all up down"` will only fire when `up` and `down` have both been pressed like usual. The bind can only fire again if both `up` and `down` have been released. Normally, the bind can fire again even if only one key has been released. |
| `only` | [boolean](#boolean) | With this value set, all omitted **key** options will be set to false. Options such as `onGround`, `running` or `facingDirection` are unaffected, as these options can not be pressed or released.<br>An example: `"only primaryFire up"` will be interpreted as `primaryFire=true up=true altFire=false left=false` et cetera.|
| `aimOffset` | [vec2](#vec2) | Value indicating how far `position`, `aimPosition` and `aimRelative` may be off. Defaults to `2,2`.<br>An example:  `"aimRelative=20,25 aimOffset=2,10"`. Valid: `aimRelative` between `(18,15)` and `(22,35)`. |
| `time` | [float](#float) | Value indicating how long the other input options should match before running the function.<br>With `repeatable` set, the bind function will still fire every update as long as the bind is active. |
