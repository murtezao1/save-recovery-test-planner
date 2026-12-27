# ![Save Recovery Test Planner](docs/gate.svg)

**The game loads checkpoint 7. Why does the player have the key from 8?**

Give Codex your save rules and get a prioritized recovery test plan. Each case names the exact interruption, what must survive, what must never happen and the evidence to collect.

## Try it without installing

Open this folder in Codex and paste the fictional example below.

> Read SKILL.md and apply it to this synthetic case. A local JSON manifest selects committed generation 7 (gate locked, no key). Generation 8 (gate open, key held) is staged. Plan tests immediately before and after the manifest commits. No backup or sync. Plan only.

## Lantern Gate · Where does the save change?

**Planned and unexecuted.** For this example, assume the manifest switches atomically between whole generations. Start each P0 case with a fresh fictional slot. Stop the process on either side of the switch.

![Before commit expect 7, locked gate and no key. After commit expect 8, open gate and key held. Reject mixed states. Compare the screen, manifest and fields on two reopens.](docs/boundary.svg)

On both reopens, compare the visible gate and inventory with the selected generation and a separate dump of its fields. A locked gate with the new key fails the contract even if the game starts. If the commit boundary is unknown, ask what makes the new generation durable before fixing the expected result.

## Relay Tickets · Can a reward land twice?

**Planned and unexecuted.** A profile has 40 credits. Event R9 adds 10. The journal delivers it again after an interruption.

**With a documented once-per-profile rule and atomic update**, plan for 40 credits and no R9 marker before commit, or 50 and one marker after commit. After redelivery, expect 50 and one marker in both cases. Compare the wallet and ledger. A balance of 60 would expose a duplicate grant.

**With both rules unknown**, target the gap between updating the balance and recording R9. Capture both values across redelivery. Leave the expected repair open. Ask which duplicate rule applies and whether the two writes commit together.

[Explore the fictional cases](tests/cases.md) · [Review the acceptance criteria](tests/acceptance.md)

## Optional installation

From the unpacked folder on macOS or Linux, copy the single runtime file into a fresh directory.

```sh
base="$HOME/.agents/skills"
dest="$base/save-recovery-test-planner"
mkdir -p "$base" && mkdir "$dest" && cp SKILL.md "$dest/"
```

To uninstall, move only the installed folder outside the skill directories. Automatic discovery and CLI routing remain unverified.

Use invented values and sanitized specifications. This Markdown-only skill plans checks. It never runs recovery tests, repairs files or establishes durability.

Licensed under the [MIT License](LICENSE).
