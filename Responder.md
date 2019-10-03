# Responder

## Overview
Responders run a condition check in the background, then execute a payload when it becomes true.

## Syntax

```
Responder(conditionPayload, onTrigger, ...)
```
```
Responder([conditionPayload, onTrigger, ...])
```

- `conditionPayload`: A payload that returns a Boolean value.
- `onTrigger`: A payload that runs when `conditionPayload` starts to return true.

## Optional Arguments

| Name    | Arguments    | Description    |
| --- | --- | --- |
| `keepAlive` | 0 | If given, the responder remains active even after the condition is met. |
| `onUntrigger` | 1 | Specify a payload to run when the condition becomes false from true. Only valid when `keepAlive` is set. |
| `onInterrupt` | 1 | Specify a payload to run when interrupted. |
| `forceHelper` | 0 | If given as a flag, the agent will always be hosted by the global helper. |


## Examples

### Example 1: Self-destruct when `hp` reaches 0 or below.

**Script: `is_dead`**
```
///@func is_dead()
return hp <= 0;
```

**Create (`obj_player`)**
```
hp = 5;
Responder(is_dead, [callback_user, 13]);
```

**User event 13 (`obj_player`)**
```
effect_create_above(ef_ring, x, y, 1, c_white);
instance_destroy();
```

### Example 2: Play `snd_into_water` when going underwater and `snd_outof_water` when leaving water.

**Script: `is_underwater`**
```
///@func is_underwater()
return place_meeting(x, y, obj_water);
```

**Script: `sfx_play`**
```
///@func sfx_play(snd)
return audio_play_sound(argument0, 1, false);
```

**Create (`obj_player`)**
```
Responder(is_underwater, [sfx_play, snd_into_water], "keepAlive", "onUntrigger", [sfx_play, snd_outof_water]);
```