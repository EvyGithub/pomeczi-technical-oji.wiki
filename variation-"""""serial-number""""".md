originally on discord

I think a basic one is

`#@-#i-#w-#@c-?k-#p-#@t#x`

where `#` is number, `@` is letter, `?` is 0/1 (boolean)

- `#@` is board size. `#` and `@` should be the furthest cell from 1a (topleft). aisoja is `4d`. if board isn't rectangular, measure from the most topleft corner to bottomright, and also know you might have a mental disorder.
- `#i` is number of players. aisoja is `2i`
- `#w` is win condition. `0` = no pieces left, `1` = can't move or no possible moves (doesn't consider if pieces are placed or not), `01` = `0` AU `1`, `2` = other (or a custom condition, like getting into crippling debt or getting deported ingame). aisoja is `01w`
- `#c` is `c`zaszo/storage/hand. determines whether a hand/storage exists. `0` = no storage at all, `1` = limited (has capacity) AU forced placement (e.g. the variation has a rule were you must place a piece if you can), `2` = no capacity limit (or limit is the total amount of pieces you have), AND can place whenever. `e` = extended (for things that aren't pieces, like a fucking currency), but cannot be used on its own, so must be put before `k`. aisoja is `2c`, taz*ri is `2ec`.
- `#k` is number of types of pieces (not teams). `k` comes from "kateg-". aisoja is `2k` (linjo i kiroso)
- `#p` is total `p`ieces. `p` comes from "pom-", but can also be "pieces". aisoja is `6p` (4eczi + 2kirosi)
- `#@t` is how pieces move. since most games have more than 1 type, `#` should be based off of the most common piece/move present in the game (or the piece that has the highest amount in game). `0` = can't move at all, `1` = can move freely hjkl (these do not specify how many spaces, only direction), `01` = can only move when pushed by something else, `2` = only diagonally, `12` = hjkl or diagonal, `3` is other. add `c` for conditionally. aisoja is `1t`
- `#@x` is how pieces push other pieces. same as `#@t`, based off of most common piece. `0` = cannot push whatsoever, `1#` = chain push in the direction only, allowed up to `#` more pieces. Use `10x` for no limit. `2#` = same as `1#` but does not have to be in the push direction. add `c` for conditionally. aisoja is `11x`