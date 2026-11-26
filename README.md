# One Word, First Thought — `psithurism`

[![Competition](https://make.fun/badge/u-0xkianno-one-word-first-thought-106abaf8.svg)](https://make.fun/c/u-0xkianno-one-word-first-thought-106abaf8)
[![Rank](https://make.fun/badge/u-0xkianno-one-word-first-thought-106abaf8/Samot72/u-0xkianno-one-word-first-thought-106abaf8-entry/rank.svg)](https://make.fun/c/u-0xkianno-one-word-first-thought-106abaf8)
[![Reward](https://make.fun/badge/u-0xkianno-one-word-first-thought-106abaf8/Samot72/u-0xkianno-one-word-first-thought-106abaf8-entry/reward.svg)](https://make.fun/c/u-0xkianno-one-word-first-thought-106abaf8)

Entry for the [make.fun](https://make.fun/c/u-0xkianno-one-word-first-thought-106abaf8) competition
**"One Word, First Thought"** ($5 prize, top 7 share it; deadline 02:40 WIB 27 Nov 2026).

## The word

> psithurism

*psithurism* — the sound of wind whispering through trees. The first word
that comes to mind, no second draft: vivid, surprising, and a little strange
to say out loud — exactly the spark of wit the brief asks for, and nobody's
safe filler. 10 Unicode code points.

## How it works

`main.ts` (Node 22, no dependencies) validates the word — 1–24 Unicode code
points, a single lowercase word with no whitespace — and writes it byte-exact,
with no trailing newline, to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output`), then reads it back to verify.

## Verify locally

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-u-0xkianno-one-word-first-thought-106abaf8 node main.ts
cat /tmp/test-u-0xkianno-one-word-first-thought-106abaf8/entry.txt
```

Expected output: `wrote .../entry.txt: "psithurism" (10 characters)`, and the
file contains exactly `psithurism` with no trailing newline.

## License

MIT — see [LICENSE](LICENSE).
