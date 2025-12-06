For the sole reason of "I felt like it", I made a chess-styled notation system that can follow a pomeczi game.

Here's how it works, in a probably really badly explained way:

# coordinates
A 4x4 pomeczi board has coordinates `a1`~`d4`, `a1` being the top left corner (from the puko perspective) and `d4` being the bottom right. In the "standard view", `a`, `b`, `c`, `d` will always be on top/bottom side (represents "x" coordinate), and `1`, `2`, `3`, `4` will always be on the left/right side (represents "y" coordinate).

The "standard view" is the same as chess, so that `a1` is always in the same location for everyone playing or spectating.

Note: Coordinates can be in any order (number-letter or letter-number), so `3c` and `c3` are the same.

kirosi are written with 2 points, with the common value merged (because it is a 1x2 or 2x1 piece). If you see `2ab`, that means a horizontal kiroso is on the 2 spaces `2a` and `2b`. Similarly, `12c` would be a vertical kiroso covering `1c` and `2c`.

# actual game notation
Coordinates aren't enough to represent a game, so here is everything else.

For consistency purposes, please do NOT capitalise any letters.

## general format
The most simple turn (placing 1 piece) is notated like this: `n-xy` (eczo) or `n-xyz` (kiroso).

A very simple turn is moving 1 piece by 1 space without pushing anything, notated like this: `n-x>y` where a piece moves from `x` coordinate to `y` coordinate. A kiroso moving from 12a to 23a would be `n-12a>23a`, even though that is an invalid move because it moves without pushing something.

A more complicated turn (4d pushes 3cd to 2cd) is notated like this: `n-4d>3d+2cd`.

And an even more complicated one (34c pushes 4d and 23d off the board) is notated like this: `n-34c>34d/xe/xk`, where `x` is either `p` or `l`. (`e` and `k` mean **e**czo and **k**iroso, so `pk` would be a puko kiroso.

A turn will always start with `n-`, where `n` is either `p` or `l`, representing **p**uko or **l**injo, the 2 teams.

Everything else will be explained in more detail below, like pushing and eating pomi. All other operations are always prefixed with some symbol (e.g. `+4d`), which means you can add it to the base notation.

## team indicator
Any turn will ALWAYS start with `p-` or `l-`, which indicates who did that move.

## simple move
Any turn that isn't placing a piece will always have `x>y` at the start (well after `n-` obviously), which signifies that a piece goes from `x` coordinate to `y` coordinate.

example: `n-2c>3c`

## push on board (`+x`)
A turn that pushes on a is signified with `+x`, where `x` is the destination of the piece that was pushed. This can be used up to 2 times (like `+x+y`), for when a kiroso pushes 2 pieces at once using its long side.

## push off board (`/xy`)
A turn that pushes off a board ("eating") is signified with `/xy`, where `x` is the team that receives the piece (either `p` or `l`), and `y` is the piece that was "eaten" (either `e` or `k`). This can be chained up to 2 times (`/lk/pe`), for when a kiroso pushes off 2 pieces using its long side. The location is never specified, because nobody cares and it's not needed.