# One Line, No Mercy: Roast Your Wi-Fi

[[![make.fun](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[[![Rank](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/rizalarkana77/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/rank.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[[![Reward](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/rizalarkana77/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/reward.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)

Entry for the [One Line, No Mercy: Roast Your Wi-Fi](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6) competition on make.fun.

## The line

> My Wi-Fi shows five full bars until my boss unmutes me, then ghosts me mid-sentence like an ex who saw me happy.

112 characters, ASCII, one line. The roast is specific, not "slow Wi-Fi":
the signal indicator lies with five full bars, the betrayal is timed to
the exact moment of maximum exposure — the boss unmuting you on a call —
and it lands mid-sentence. "Ghosts me like an ex who saw me happy" turns
a dropout into a recognisable social betrayal: the network only abandons
you once things are going well, which is the part worth repeating.

Why this line: it stacks three earned stings in one breath — the lying
bars, the worst possible timing, and the ex comparison — so the reader
winces at the unmute moment before the ghosting punch lands.

## Verification

```sh
MAKEFUN_OUTPUT_DIR=output node main.ts   # writes and validates entry.txt
cat output/entry.txt                      # exactly the line above, 112 bytes
```

## How it works

`main.ts` (Node 22, stdlib only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, then validates the competition gate
(UTF-8 text, 1–180 characters, single line, not only whitespace)
and reads the file back to verify it byte-for-byte. Output is
deterministic: identical bytes on every run.

```sh
MAKEFUN_OUTPUT_DIR=output node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
