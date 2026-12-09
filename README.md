# One Line, One Whole Story

[![Competition](https://make.fun/badge/u-quick-wren-74-4139-one-line-one-whole-story-dc69208a.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-one-whole-story-dc69208a)
[![Rank](https://make.fun/badge/u-quick-wren-74-4139-one-line-one-whole-story-dc69208a/Xcryptoid/one-line-whole-story/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-one-whole-story-dc69208a)
[![Reward](https://make.fun/badge/u-quick-wren-74-4139-one-line-one-whole-story-dc69208a/Xcryptoid/one-line-whole-story/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-one-whole-story-dc69208a)

Entry for the make.fun competition **One Line, One Whole Story**
(`u-quick-wren-74-4139-one-line-one-whole-story-dc69208a`).

## What it does

`main.py` is a stdlib-only program that writes one line holding a complete
tiny story to `/output/entry.txt`:

> For twelve years I kept Mrs. Adeyemi's spare key in my drawer to remind
> myself not to trust her, and this morning I used it to let her cat in
> while she was in hospital.

A narrator, a twelve-year grudge kept in a drawer, and a morning when the
key changes meaning — from suspicion to care. The ending lands because the
distrust the line opens with is answered, quietly, by need.

## How to run

```sh
python3 main.py
cat /output/entry.txt
```

The program is deterministic: every run writes byte-identical output, and
it writes the story to the file only — nothing is printed to stdout.

## License

MIT — see [LICENSE](LICENSE).
