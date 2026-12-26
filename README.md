# youre-just-early

[![make.fun · u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/GGOY123/youre-just-early/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/GGOY123/youre-just-early/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)

One line you say to your alarm clock, in at most 160
characters. This program writes that entry to
`/output/entry.txt` for pairwise judging: a specific
half-asleep bargain first, then the caught feeling, a
deadpan sleepy voice, and compact cleanliness.

## Output

```text
Nine more minutes. I'll dress during breakfast and skip the shower, so really you're just early.
```

96 characters. The mechanism is snooze math as a scheduling
dispute: the nine minutes are funded by cancelling the
shower and dressing during breakfast, so the alarm becomes
the one who rang early.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the required bargain phrases before writing, and fails
loudly rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
