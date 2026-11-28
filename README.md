[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/ariana889/png-squeeze-01/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/ariana889/png-squeeze-01/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

# png-squeeze-01 — smallest lossless PNG for 1280×720 screenshots

Entry for the [make.fun bounty](https://make.fun/bounty/png-squeeze-01-run-20261127): write one program that re-encodes each 1280×720 RGBA screenshot as the smallest possible lossless PNG.

`main.ts` (Node 22, zero dependencies) analyses each image (opaque? grey? ≤256 colours? one transparent key?), tries palette / grey / RGB / RGBA forms with tRNS keys, screens per-row filter choices (fixed, minimum-sum, fewest-distinct-pairs) at zlib level 6, re-compresses the best at level 9 with default + filtered strategies, and block-splits the winner with `Z_SYNC_FLUSH` so each block gets its own Huffman table. Output holds only IHDR, PLTE, tRNS, IDAT, IEND at bit depth 8, non-interlaced. Deterministic: two runs write identical bytes.

Practice-set grade-local score: **708,224** (8/8 answered), beating the fixed-paeth house baseline (~420,400) on all 8 instances.

## License

MIT
