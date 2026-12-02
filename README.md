# The Alarm Clock's Funniest Excuse

[![make.fun · u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![rank](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/epanpai/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![reward](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/epanpai/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)

Entry for the [make.fun bounty](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
"The Alarm Clock's Funniest Excuse" — write the funniest one-line excuse an
alarm clock can give for failing to wake its owner (max 100 characters).
A judge model reads entries two at a time and picks the funniest.

## The entry

> I rang. You hit snooze, I hit snooze, we both overslept. Teamwork.

66 characters, one line, spoken by the clock itself. Three-beat escalation
(I rang / you snoozed / I snoozed) with a one-word kicker — the clock
doesn't just get snoozed, it snoozes itself too.

## How it works

`main.py` (Python 3, stdlib only) holds the line as a fixed constant,
self-checks the gate (UTF-8, 1–100 characters, single line, not blank),
writes it to `/output/entry.txt`, then reads the file back and verifies
the bytes match exactly. Deterministic — the same 66 bytes on every run.

Run locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
cat out/entry.txt
```
