# Worker

## Overview
Workers provide a host for executing a payload repeatedly in the background, stopping when it starts returning true. This actor allows you to dynamically inject Step event behaviour into any target.

## Syntax

```
Worker(work, workArg, <...>)
```
```
Worker([work, workArg, ...])
```

- `work`: A script that can optionally take up to 3 arguments:
    - `workArgs` for the payload argument
    - `memory` array for worker-specific memory (useful for background tasks)
    - `interrupting` Boolean for whether to clean up right away due to interrupt
- `workArg`: An argument to pass to the work script.

## Optional Parameters

| Name    | Arguments    | Description    |
| --- | --- | --- |
| `onDone` | 1 | Specify a payload to run when the worker reports that its work is done. |
| `onInterrupt` | 1 | Specify a payload to run when interrupted. |
| `cleanOnInterrupt` | 0 | If given, run the work payload one more time upon being interrupted (third argument to `work` will be true). |
| `forceHelper` | 0 | If given as a flag, the agent will always be hosted by the global helper. |

## Examples

### Example 1: Pin subsidiary instances to a master at the same relative location

**Script: `follow_master`**
```
///@func follow_master([relX, relY, masterId])
///@param [relX, relY, masterId]
var masterId = argument0[2];
if (instance_exists(argument0[2])) {
    x = masterId.x+argument0[0];
    y = masterId.y+argument0[1];
    return false;
} else {
    instance_destroy();
    return true;
}
```

**Script: `instance_create_relative(relX, relY, obj)`**
```
///
with (instance_create_layer(x+argument0, y+argument1, layer, argument2)) {
    Worker(followMaster, [argument0, argument1, other.id])
}
```

### Example 2: Keep track of the frame numbers of animated drawn sprites.

**Script: `drawn_sprites`**
```
///@func drawn_sprites(args, mem)
///@param args
///@param mem
// Initialize first run
var n = array_length_1d(argument1);
var i, ii;
if (n == 0) {
    n = array_length_1d(argument0) div 5;
    i = 1;
    ii = 0;
    repeat (n) {
        argument1[@ ii++] = argument0[i];
        i += 5;
    }
}
// Move frames
i = 0;
ii = 0;
repeat (n) {
	var frames = sprite_get_number(argument0[i]);
    var frame = argument1[ii]+argument0[i+2];
    if (frame >= frames) frame -= floor(frame/frames)*frames;
    if (frame < 0) frame += ceil(-frame/frames)*frames;
    argument1[@ ii++] = frame;
    i += 5;
}
return false;
```

**Script: `draw_drawn_sprites`**
```
///@func draw_drawn_sprites(worker)
///@param worker
var param = gmtwerk_worker_param(worker);
var mem = gmtwerk_worker_memory(worker);
var len = array_length_1d(mem);
var ii = 0;
for (var i = 0; i < len; ++i) {
    draw_sprite(param[ii], mem[i], x+param[ii+3], y+param[ii+4]);
    ii += 5;
}
```

**Create (`obj_example`)**
```
dspWorker = Worker(drawn_sprites, [spr_eye, 0, 1, -32, 0, spr_eye, 0, -1, 32, 0, spr_mouth, 0, 1, 0, 64])
```

**Draw (`obj_example`)**
```
draw_drawn_sprites(dspWorker);
```
