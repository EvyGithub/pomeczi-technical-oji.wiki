# board state notation  
1 string containing the stored information on a standard 4x4 pomeczi board
<hr>

This is mainly used to generate images with a soon-to-be [imagemagick](https://imagemagick.org/) script, or save board states to come back to later.

A board string will always look like this `x/x/x/x;x/x/x/x;x/x/x/x;x/x/x/x`, where `x` is a value that represents a eczo, or any of the directions of half of a kiroso. For simplicity reasons, I will replace the `;` with a newline and add spaces to line everything up in a grid. The first `x/x/x/x` is 1a\~1d, the second is 2a\~2d, the last is 4a\~4d.

# eczo
Very simple. `pe` or `le` wherever it goes.

# kiroso
Since I don't care, kiroso is `pk?` or `lk?`, where `?` is a direction that the open side is on, either `h`, `j`, `k`, or `l`.

So, a puko kiroso on 23a would be
```
###/###/###/###
pkj/###/###/###
pkk/###/###/###
###/###/###/###
```
where `###` is anything. Cells can be empty/blank, and is represented by `###//###`. This is not a fixed-width expression, and probably should be parsed with some kind of string split operation. (I would use python `.split("/")`)