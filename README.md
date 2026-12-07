# Tiny checkers engine (4 KB)

A Python 3.13 checkers engine for the make.fun bounty
`tiny-checkers-01-run-20261201`, in a single `main.py` (3,081 bytes,
zlib+b85 packed; the plain engine it unpacks is an iterative-deepening
alpha-beta search with a transposition table, killer/history ordering,
capture extension, and a piece-square/material evaluation).

It plays every game through the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`, `POST /resign` unused), searching to a
fixed node budget (never a clock), so trials replay byte for byte.
Local practice trial 0: Elo 1218 (6W/16D/2L), replay matched.

## Run

    MAKEFUN_ENV_URL=http://store:8080 python3 main.py

## Grade locally

From inside the unpacked kit:

    node cli/makefun.mjs grade-local --kit . --bot <repo> --driver docker

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hushmonkey/makefun-tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hushmonkey/makefun-tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201
Referral: https://make.fun/r/0wpdpz4w
