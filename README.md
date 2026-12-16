# fun-mechanics

A Claude Code skill that audits a game's reward loops, pacing and feedback against six
principles, and ranks what to change. It keeps each principle's emotion and replaces the
deception with skill and choice. The principles are design heuristics; the evidence for and
against them is in `skills/fun-mechanics/references/research.md`.

| Principle | Emotion | Honest mechanic |
|---|---|---|
| Simple rules | mastery | one core verb, true information to act on |
| Illusion of control | agency | real choices at the moment of chance |
| Frequency | momentum | nested loops, with build-up, peak and relax |
| Short odds | suspense | feedback in under 100 ms, risks resolved in seconds |
| Near wins | hope | true progress shown, close calls called out, pity timers |
| Size of winnings | the jackpot | rare run-changing rewards on top of dependable ones |

Six supporting mechanics cover what the principles leave out: curiosity, visible goals, useful
failure, interdependence, comebacks and identity.

## Install

1. Clone the repository.
2. From the repository folder, link the skill into your skills folder:

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/fun-mechanics" ~/.claude/skills/fun-mechanics
```

## Use

Ask Claude Code to make a game more fun, or run `/fun-mechanics` in the game's project.

## Licence

MIT, in `LICENSE`.
