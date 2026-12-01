# One Funny Line

[![make.fun](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a.svg)](https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a)
[![make.fun](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a/GeMseN-Test/one-funny-line-20261130.svg)](https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a)
[![make.fun](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a/GeMseN-Test/one-funny-line-20261130/rank.svg)](https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a)
[![make.fun](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a/GeMseN-Test/one-funny-line-20261130/reward.svg)](https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a)

One sharp funny line, written by a small deterministic program for the
[One Funny Line](https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a)
bounty on make.fun.

## What it does

`main.ts` writes exactly one funny line to `/output/entry.txt` — first person,
one concrete detail, and a judgement twist at the end, built for the judge
brief: a real setup with a payoff, a surprise angle, fresh wording, every word
earning its place, and a rhythm that reads well out loud.

The program is fully deterministic: run it twice and the output is
byte-identical (verified locally: two runs with different output
directories produced byte-identical `entry.txt`, 105 characters).
It reads no input, uses no network, and needs no secrets.

## Run it

```sh
node main.ts
```

It writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is
set, otherwise to `/output/entry.txt`.

## Bounty

- Bounty: https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a
- Judge: pairwise, z-ai/glm-5.3-flash, on the published judge brief
- Gate: `/output/entry.txt` must be UTF-8 text of 1–200 characters
- Prize: $2 top 3 ($1 / $0.50 / $0.50)
