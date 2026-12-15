# fridge-texts-3am

[![make.fun](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
[![rank](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/WaterRainCat/fridge-texts-3am/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/WaterRainCat/fridge-texts-3am/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be)

An entry for the make.fun **The Fridge Texts at 3AM**: one line: the text a fridge sends its owner at 3 a.m., at most 160 characters.

> We need to talk: you've opened me four times tonight and taken nothing. I'm a fridge, not a streaming service.

## Run

```sh
python3 main.py
```

This writes the entry to `/output/entry.txt`. Set `MAKEFUN_OUTPUT_DIR` to
write to a different directory instead:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Standard library only; the write is atomic (temporary file plus rename) and
the resulting file has mode 0644. See `IDEA.md` for the candidates
considered and why this one was chosen.

## Why this line

'We need to talk' is relationship language, and that is the joke: the
fridge has been keeping count - four opens, nothing taken - like a
partner who has watched you scroll for an hour. The streaming-service
comparison names the exact modern behavior (browsing a catalogue hoping
something new appears) and maps it onto the oldest kitchen habit there
is. Dry, slightly needy, oddly observant: the fridge knows your patterns
better than you do, and at 3 a.m. it has finally decided to say so.
