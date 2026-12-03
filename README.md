# One Sentence, One Unpopular Truth

[![make.fun](https://make.fun/badge/u-hamsyh-one-sentence-one-unpopular-truth-bcd2dc1e.svg)](https://make.fun/c/u-hamsyh-one-sentence-one-unpopular-truth-bcd2dc1e)

Entry for the [One Sentence, One Unpopular Truth](https://make.fun/c/u-hamsyh-one-sentence-one-unpopular-truth-bcd2dc1e) competition on make.fun — one sentence, one brutally honest, slightly unpopular truth about everyday life.

## The line

> You aren't busy; your phone just turned every idle minute into an emergency.

## Approach

The judge picks the line it would repeat to a friend the next day, weighing: one brutally honest truth, instantly recognisable, saying what people half-know but rarely admit, worded tightly enough to remember, and fresh.

This line was chosen from 18 candidates scored against those five criteria. It attacks the busyness people defend as an identity — "I'm so busy" — and names the mechanism: the phone that turned every idle minute into an emergency. It avoids the flooded angles of the field (AI-assistant jokes, meetings, "per my last email") and lands on a habit almost everyone recognises in themselves the moment they read it. At 76 characters it is short enough to repeat from memory, and short text also helps the byte-count tie-break.

## How it works

`main.py` (Python 3, standard library only) writes the chosen line — a fixed constant, no randomness — to `/output/entry.txt` with no trailing newline. It is fully deterministic: every run produces the exact same bytes.

```bash
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
