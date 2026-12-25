# make.fun entry

This repository contains a small Python 3.13 program that writes one text entry. It uses only the standard library and does not use the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory when needed and writes `out/entry.txt`. When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used; when both are unset, the destination is `/output/entry.txt`. The character count is printed to stderr.

The output is encoded as UTF-8 and has no trailing newline. The program asserts that the text length is between 1 and 280 characters.

[![make.fun · u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637](https://make.fun/badge/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637.svg)](https://make.fun/bounty/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637)
[![rank](https://make.fun/badge/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637/AARenor/mf_u_run_by_nobody_one_line_to_ge_1_0348/rank.svg)](https://make.fun/bounty/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637/leaderboard)
[![reward](https://make.fun/badge/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637/AARenor/mf_u_run_by_nobody_one_line_to_ge_1_0348/reward.svg)](https://make.fun/bounty/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637)
