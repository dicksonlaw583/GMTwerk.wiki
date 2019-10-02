# Delayer

## Overview

A delayer executes a payload in the future after a certain delay. This can be used to replace one-shot alarms.

## Syntax

```
Delayer(timeUnits, payload, <...>);
```

- `timeUnits`: The amount of time to delay before executing the payload.
- `payload`: The payload to execute after the delay.

## Optional Parameters

| Name    | Arguments    | Description    |
| --- | --- | --- |
| `onInterrupt` | 1 | Specify a payload to run when interrupted. |
| `runOnInterrupt` | 0 | If given, run the payload once when interrupted. |
| `forceHelper` | 0 | If given as a flag, the agent will always be hosted by the global helper. |

## Examples

### Example 1: Shoot a bullet with the space key and a cooldown of 0.5 seconds.

**Create event (`obj_player`)**
```
can_shoot = true;
```

**Step event (`obj_player`)**
```
if (keyboard_check(vk_space) && can_shoot) {
    with (instance_create_layer(x, y, layer, obj_bullet)) {
        speed = 6;
        direction = other.direction;
    }
    can_shoot = false;
    Delayer(0.5*room_speed, [gmtwerk_var_set, [InstanceVar("can_shoot"), true]])
}
```

### Example 2: Go to the room `rm_gameover` after 3 minutes, unless all `obj_enemy` instances are destroyed.

**Script: `callback_room_goto`**
```
///@func callback_room_goto(rm)
///@param rm
room_goto(argument0);
```

**Create event (`obj_controller`)**
```
gameover_delayer = Delayer(180*room_speed, [callback_room_goto, rm_gameover]);
```

**Step event (`obj_controller`)**
```
if (!instance_exists(obj_enemy) && !is_undefined(gameover_delayer)) {
    gmtwerk_actor_interrupt(gameover_delayer);
    gameover_delayer = undefined;
}
```