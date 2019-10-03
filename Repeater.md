# Repeater

## Overview

A repeater executes a payload periodically. This can be used to replace self-restarting alarms.

## Syntax

```
Repeater(timeUnits, payload, <...>);
```

- `timeUnits`: The amount of time to delay before executing the payload for the first time. By default, this is also the amount of time between adjacent executions of the payload.
- `payload`: The payload to execute after the delay.

## Optional Parameters

| Name    | Arguments    | Description    |
| --- | --- | --- |
| `times` | 1 | If given, perform the payload only this many times and then expire automatically. (Default: `undefined` for repeating forever) |
| `reloadTime` | 1 | . Override the amount of time between adjacent executions of the payload. (Default: `timeUnits`) |
| `onDone` | 1 | Specify a payload to run when the limited number of recurrences specified by `times` has elapsed. If a delayer is set to repeat forever, this will only execute if forced by `gmtwerk_actor_done()`. |
| `onInterrupt` | 1 | Specify a payload to run when interrupted. |
| `runOnInterrupt` | 0 | If given, run the payload once when interrupted. |
| `forceHelper` | 0 | If given as a flag, the agent will always be hosted by the global helper. |

## Examples

### Example 1: Spawn an asteroid off the top of the screen at a random `x` position every 2 seconds.

**Create (`obj_asteroid_controller`)**
```
Repeater(2*room_speed, spawn_asteroid);
```

**Script: `spawn_asteroid`**
```
instance_create_layer(irandom_range(100, room_width-100), -100, layer, obj_asteroid);
```

### Example 2: Upon pressing space, create 5 bullets with a delay of 0.25 seconds between each.

**Create (`obj_player`)**
```
can_shoot = true;
```

**Step (`obj_player`)**
```
if (keyboard_check_pressed(vk_space) && can_shoot) {
    can_shoot = false;
    Repeater(1, [callback_user, 9], "times", 5, "reloadTime", 0.25*room_speed, "onDone", [gmtwerk_var_set, [InstanceVar("can_shoot"), true]]);
}
```

**User Event 9 (`obj_player`)**
```
instance_create_layer(x, y, layer, obj_bullet);
```