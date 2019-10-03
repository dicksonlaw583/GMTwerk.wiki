# Timekeeper

## Overview

A timekeeper keeps an internal clock and executes payloads at specified time points, then expires after the last payload is done. This can be used to replace timelines.

## Syntax

```
Timekeeper(startTimeUnits, [timeUnit0, payload0, ...], <...>)
```
```
Timekeeper([startTimeUnits, [timeUnit0, payload0, ...], <...>])
```

- `startTimeUnits`: The time to start at. If this is positive, it is a countdown timer. Otherwise, it is a count-up timer.
- `[timeUnit0, payload0, ...]`: A 1D array alternating between points in time and their corresponding payloads. This is similar to the relationship between moments and their associated actions in a timeline.

## Optional Arguments

| Name    | Arguments    | Description    |
| `onInterrupt` | 1 | Specify a payload to run when interrupted. |
| `forceCountup` | 0 | If given, force the timer to count up even when `startTimeUnits` is positive. |
| `keepGoing` | 0 | If given, the internal timer will continue beyond the last moment without expiring. |
| `forceHelper` | 0 | If given as a flag, the agent will always be hosted by the global helper. |

## Associated Functions

- `gmtwerk_timekeeper_time(timekeeper)`: Return the internal clock of the timekeeper.
- `gmtwerk_timekeeper_timestr(timekeeper, format)`: Return a string representing the time of the timekeeper's internal clock. The `format` string accepts these template values:
    - `<h>`, `<m>`, `<s>`: The hour, minute and second figures of a standard `hh:mm:ss` representation of time.
    - `<H>`, `<M>`, `<S>`: Total number of completed hours, minutes and seconds.
- `gmtwerk_timekeeper_timestr_delta(timekeeper, format)`: Same as above, but using delta timing instead.

## Examples

### Example 1: Create 6 rainbow-coloured bullets in sequence with a delay of 0.25 seconds in between when space is pressed.

**Create (`obj_player`)**
```
can_shoot = false;
```

**Step (`obj_player`)**
```
if (keyboard_check(vk_space) && can_shoot) {
    Timekeeper(0, [
        0.00*room_speed, [shoot, c_red],
        0.25*room_speed, [shoot, c_orange],
        0.50*room_speed, [shoot, c_yellow],
        0.75*room_speed, [shoot, c_lime],
        1.00*room_speed, [shoot, c_blue],
        1.25*room_speed, [shoot, c_fuchsia],
        1.50*room_speed, [gmtwerk_var_set, [InstanceVar("can_shoot"), true]]
    ]);
}
```

**Script: `shoot`**
```
///@func shoot(colour)
///@param colour
with (instance_create_layer(x, y, layer, obj_bullet)) {
    speed = 5;
    direction = other.direction;
    image_blend = argument0;
}
```

### Example 2: A 90-second timekeeper that gives 3 warning beeps on its 3 final seconds and goes to `rm_gameover` when it elapses.

**Create (`obj_controller`)**
```
tk = Timekeeper(90*room_speed, [
    3*room_speed, [callback_user, 8],
    2*room_speed, [callback_user, 8],
    1*room_speed, [callback_user, 8],
    0, [callback_user, 9]
]);
```

**User event 8**
```
audio_play_sound(snd_warning_beep, 1, false);
```

**User event 9**
```
room_goto(rm_gameover);
```

**Draw**
```
draw_set_font(fnt_time);
draw_set_colour(c_white);
draw_text(x, y, gmtwerk_timekeeper_timestr(tk, "<m>:<s>"));
```
