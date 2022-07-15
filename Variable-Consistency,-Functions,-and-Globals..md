This page describes "good to know" details about particular variables and functions in the game.  
These notes should not be considered a hard rule.  
Refactoring is encouraged, but will become harder the further along we get.  

## Variable Consistency
  All timers and timer calculations should round down via `floor()`.
  See the [draw event](https://github.com/drew-leeyoung/33minutes/blob/d7f447469c01b5efca2d22e055324c0a739ecce4/33minutes/objects/obj_game_timers/Draw_0.gml#L11) in `obj_game_timers` and the [toClock()](https://github.com/drew-leeyoung/33minutes/blob/f318669e1be71c9a8abf9e2bd41e575207890efe/33minutes/scripts/toclock/toclock.gml) custom script.
## Functions
  `draw_set_alpha()` must be set before a draw event due to a helper function for timer flashing.
  [The step event](https://github.com/drew-leeyoung/33minutes/blob/d7f447469c01b5efca2d22e055324c0a739ecce4/33minutes/objects/obj_game_timers/Step_0.gml#L4) in `obj_game_timers` is a constantly updating sine curve used to oscillate between alpha -1 and alpha 1.
## Globals
Global variables should be defined in game objects (i.e. `obj_game_ctl`, `obj_game_timers`).