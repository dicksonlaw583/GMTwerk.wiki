# Tweener

## Overview
Tweeners smoothly transition a selector value to a new value over time. This can be used as a foundation for many animation effects.

## Syntax
```
Tweener(subjectSelector, targetValue, ...);
```
```
Tweener([subjectSelector, targetValue, ...]);
```

- `subjectSelector`: The selector to use.
- `targetValue`: The value to transition towards.

## Optional Arguments

| Name    | Arguments    | Description    |
| --- | --- | --- |
| `type` | 1 | The full-form tweening payload to use. See [Optional Shortcut Arguments](#Optional-Shortcut-Arguments) for shorter alternatives to this argument. (Default: `[tn_normal, [te_swing, floor(room_speed/3)]]`) |
| `onDone` | 1 | Specify a payload to run upon reaching the target value. |
| `onLost` | 1 | Specify a payload to run when the selector's target no longer exists. |
| `onInterrupt` | 1 | Specify a payload to run when interrupted. |
| `stayOnInterrupt` | 0 | If given, don't jump to the target value when interrupted. |
| `forceHelper` | 0 | If given as a flag, the agent will always be hosted by the global helper. |

## Optional Shortcut Arguments

You can use one of these arguments instead of `type` for quickly setting the tweening payload.

| Name    | Arguments    | Description    |
| --- | --- | --- |
| `eq` or `equation` | 2 | Set the tweening kernel to `tn_normal`, the tweening equation to the first argument, and the time to the second argument. |
| `eqx` or `equationExt` | 3 | Set the tweening kernel to `tn_normal`, the tweening equation to the first argument, the time to the second argument, and the blend kernel to the third argument. |
| `z` or `zenos` | 2 | Set the tweening kernel to `ten_zenos`, the jump fraction to the first argument, and the snap tolerance to the second argument. |
| `zx` or `zenosExt` | 3 | Set the tweening kernel to `tn_zenos`, the jump fraction to the first argument, the snap tolerance to the second argument, and the blend kernel to the third argument. |
| `r` or `rate` | 1 | Set the tweening kernel to `tn_fixed` and the rate of change to the argument. |
| `rx` or `rateExt` | 2 | Set the tweening kernel to `tn_fixed`, the rate of change to the first argument, and the blend kernel to the third argument. |
| `rr` or `rates` | 1 | Set the tweening kernel to `tn_flex` and the rates to the argument (should be an array). |
| `rrx` or `ratesExt` | 2 | Set the tweening kernel to `tn_flex`, the rates to the first argument (should be an array), and the blend kernel to the second argument. |


## Examples

### Example 1: Make a title drop down from above with a bouncing effect.

**Create (`obj_title`)**
```
y = -128;
Tweener(InstanceVar("y"), ystart, "eq", [te_bounce_out, 1.5*room_speed]);
```

### Example 2: Make a logo spin as it fades in.

**Create (`obj_logo`)**
```
image_angle = 0;
image_alpha = 0;
image_blend = c_black;
Tweener(InstanceVar("image_angle"), 360, "eq", te_back_out, 1.5*room_speed);
Tweener(InstanceVar("image_alpha"), 1, "eq", te_quadratic_out, 1.5*room_speed);
Tweener(InstanceVar("image_blend"), c_white, "eqx", te_quadratic_out, 1.5*room_speed, tb_rgb);
```