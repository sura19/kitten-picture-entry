# Cutest Kitten Picture Showdown

[![make.fun · u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![rank](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/sura19/kitten-picture-entry/rank.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![reward](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/sura19/kitten-picture-entry/reward.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)

Entry for the [Cutest Kitten Picture Showdown](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115) bounty on make.fun.

## The picture

A tiny orange-and-white kitten peeking out of a hand-knitted cream basket,
a small butterfly resting on its nose, big warm amber eyes looking straight
at the camera in soft golden-hour light — one kitten, one fresh little
moment, instantly endearing at a glance, with no text anywhere in the image.

## How it works

`main.ts` (Node 22, no network, no dependencies) decodes the picture embedded
in it as base64 and writes it deterministically to `/output/entry.png` — the
same bytes on every run.

```sh
node main.ts
```

Output: one PNG, 896 × 896 px, 1,017,105 bytes (under the 1 MiB gate).

## License

MIT — see [LICENSE](LICENSE).
