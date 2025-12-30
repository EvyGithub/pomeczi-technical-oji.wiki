# board state notation  
1 string containing the stored information on a standard 4x4 pomeczi board
<hr>

This is mainly used to generate images with a soon-to-be [imagemagick](https://imagemagick.org/) script, or save board states to come back to later.

A board string will always look like this `x/x/x/x;x/x/x/x;x/x/x/x;x/x/x/x-n`, where `x` is a value that represents a eczo, or any of the directions of half of a kiroso. There are 16 `x`s, which represent the 16 cells on the board. `n` is the next team's turn (`p` or `l`), ie who will play when the board is loaded (so if you save a board after a linjo turn, it will save with `p`.)

The first `x/x/x/x` is 1a\~1d, the second is 2a\~2d, the last is 4a\~4d.

For simplicity reasons, I will add a newline after `;`.

# blank
`x`. Simple enough

# eczo
Very simple. `pe` or `le` wherever it goes.

# kiroso
Since I don't care, kiroso is `pk?` or `lk?`, where `?` is a direction that the open side is on, either `h`, `j`, `k`, or `l`.

So, a puko kiroso on 23a would be
```
###/###/###/###;
pkj/###/###/###;
pkk/###/###/###;
###/###/###/###-n
```
where `###` is anything. Cells can be empty/blank, and is represented by `###/x/###`. This is not a fixed-width expression, and probably should be parsed with some kind of string split operation.

# gd
because GD can only store numbers (and/or is much easier to work with), I made a seperate version that directly translates to the save string above
| gd | string |
|----------|---------|
| `0`      | `x`     |
| `1`      | `pe`    |
| `2`      | `le`    |
| `3`      | `pkh`   |
| `4`      | `pkj`   |
| `5`      | `pkk`   |
| `6`      | `pkl`   |
| `7`      | `lkh`   |
| `8`      | `lkj`   |
| `9`      | `lkk`   |
| `10`     | `lkl`   |
