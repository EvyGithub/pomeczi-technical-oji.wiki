(originally on discord)

# variation list
| variation name | serial |
|:---:|:---:|
| [pomeczi (aisoja)](https://docs.google.com/document/d/1YU9TIT7csXiapUKa7T5nVsufLEoAXxZLhzkta5Y4ztQ/edit?usp=sharing) | `4d-2i-01ww-2c-2k-6p-1t-11x-2s` |
| [tazuri (malpomeczi)](https://docs.google.com/document/d/16QRG6HirOMMhGoSqHDvAyjSNsHbJhN7_A3Y1VqXoZww/edit?usp=sharing) | `7g-2i-1ww-2c-30k-212p-3t-3x-` |
| [pomeczi malrziva](https://docs.google.com/document/d/1dJg5MtPpmZlHaadh4W-WVW8iGBrwojbFHeUhf3nlE1U/edit?usp=sharing) | `4d-2i-01lw-2c-2k-6p-1ct-11cx-0s` |

# overcomplicated system (one could say it's ejo tazurija)
evylah 2026-01-06 16:01
> I think a basic one is `#@-#i-#w-#@c-?k-#p-#@t-#@x-#s`

where `#` is number, `@` is letter, `?` is 0/1 (boolean)

- `#@` is board size. `#` and `@` should be the furthest cell from 1a (topleft). aisoja is `4d`. if board isn't rectangular, measure from the most topleft corner to bottomright, and also know you might have a mental disorder.
- `#i` is maximum number of players. aisoja is `2i`
- `#@w` is win/lose condition. `0` = no pieces left, `1` = can't move or no possible moves (doesn't consider if pieces are placed or not), `01` = `0` AU `1`, `2` = other (or a custom condition, like getting into crippling debt or getting deported ingame). `@` is what happens upon reaching that condition (which is required). `l` = lose, `w` = win, `d` = draw. ALWAYS prioritise the win condition unless your goal is to lose (like [pomeczi malrziva](https://docs.google.com/document/d/1dJg5MtPpmZlHaadh4W-WVW8iGBrwojbFHeUhf3nlE1U/edit?usp=sharing)). this one is a bit hard to explain, but shouldn't be an issue unless you have to lose to win. aisoja is `01ww`, malrziva is `01lw`
- `#c` is `c`zaszo/storage/hand. determines whether a hand/storage exists. `0` = no storage at all, `1` = limited (has capacity) AU forced placement (e.g. the variation has a rule were you must place a piece if you can), `2` = no capacity limit (or limit is the total amount of pieces you have), AND can place whenever. `e` = extended (for things that aren't pieces, like a fucking currency), but cannot be used on its own, so must be put before `k`. aisoja is `2c`, taz*ri is `2ec`.
- `#k` is number of types of pieces (not players/teams). `k` comes from "kateg-". aisoja is `2k` (linjo i kiroso)
- `#p` is total `p`ieces. `p` comes from "pom-", but can also be "pieces". aisoja is `6p` (4eczi + 2kirosi)
- `#@t` is how pieces move. since most games have more than 1 type, `#` should be based off of the most common piece/move present in the game (or the piece that has the highest amount in game). `0` = can't move at all, `1` = can move freely hjkl (these do not specify how many spaces, only direction), `01` = can only move when pushed by something else, `2` = only diagonally, `12` = hjkl or diagonal, `3` is other/custom. add `c` for only on conditional. aisoja is `1t`
- `#@x` is how pieces push other pieces. same as `#@t`, based off of most common piece. `0` = cannot push whatsoever, `1#` = chain push in the direction only, allowed up to `#` more pieces. Use `10x` for no limit. `2#` = same as `1#` but does not have to be in the push direction. `3` is other or custom. add `c` for only on conditional. aisoja is `11x`
- `#s` is how time/stalling is handled. `0` = no stall handling (infinite loops, pushbacks, etc are allowed), `1#` = lose when repeat `#` times (repeating an identical position (although not 100% clearly defined) or what someone would consider "stalling" makes you lose upon reaching that position `#` times), `2` = illegal/invalid move (if a player does a move to "stall", that won't count as a move and they have to make another move), `3@` = timer (there is a time limit, whether it's 1 for the whole game or 1 per player), @ is `w`, `l`, xau `d`, determines what happens when time is up. you can combine multiple numbers; put them in ascending order `03ls` = stalling is allowed, but lose when time is up. `4` = other. aisoja is `2s`
