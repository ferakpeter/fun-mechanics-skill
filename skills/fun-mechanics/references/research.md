# Research notes

The sources behind the six principles, and what each one says. Most near-miss evidence
comes from studies; the game-specific studies are small.

## Motivation: Self-Determination Theory

Ryan, Rigby and Przybylski (2006), "The Motivational Pull of Video Games", found that
enjoyment and well-being after play follow how much a game satisfies three needs:
competence, autonomy and relatedness. Their measure is the Player Experience of Need
Satisfaction (PENS). Tyack and Mekler (2024) warn that many games studies cite the theory
loosely.

- Simple rules and fast feedback feed competence.
- Real choice at the moment of chance feeds autonomy.
- Shared rewards and visible team moments feed relatedness.

Sources:
- https://link.springer.com/article/10.1007/s11031-006-9051-8
- https://selfdeterminationtheory.org/player-experience-of-needs-satisfaction-pens/
- https://arxiv.org/html/2405.12639v1

## Variable rewards and near misses

- Variable reward schedules are preferred to fixed ones with the same mean, except when the
  variable range grows too wide (Princeton technical report, 2012).
- Near misses are more arousing than losses, by heart rate and self-report. In a Candy Crush study, near misses raised the urge to keep playing and the frustration.
- In one video-game experiment, near misses read as boring next to a big win: a near miss
  that is staged, not earned, does not reliably motivate.
- Critics hold that random near misses are reinforcement whether or not money is
  involved. The moderate view: in games of skill a near miss is useful feedback, and it
  should come out of a balanced difficulty curve, not a placed symbol.

Sources:
- https://www.cs.princeton.edu/techreports/2012/931.pdf
- https://link.springer.com/article/10.1007/s11469-019-00070-9
- https://link.springer.com/article/10.1007/s10899-016-9633-7
- https://www.gamedeveloper.com/design/exploitative-game-design-beyond-the-f2p-debate
- https://medium.com/design-bootcamp/the-near-miss-effect-and-almost-winning-mechanics-378de92f88a8

## Frequency: the reward cadence of the survivors genre

Vampire Survivors gives a reward about every 23 seconds; level-ups and chest openings are
its peak moments. Writers compare it and Balatro to slot machines. Researchers credit its
pull to competence and autonomy, the sense of power and of freedom. Critics, among them
Dodge Roll's co-founder, worry that the slot-machine feel pushes the genre to shallow
design.

Sources:
- https://jboger.substack.com/p/the-secret-sauce-of-vampire-survivors
- https://techxplore.com/news/2023-04-vampire-survivors-gambling-psychology-bafta-winning.pdf
- https://kotaku.com/enter-the-gungeon-balatro-vampire-survivors-roguelikes-gambling-dodge-roll-cash-grab-2000690804
- https://benjaminglover.substack.com/p/how-a-game-rife-with-gambling-mechanics

## Pacing: build-up, peak, relax

Valve's AI Director in Left 4 Dead tracks each survivor's intensity and cycles through
build-up, peak and relax. Mobs spawn only in build-up. Valve's GDC 2009 talk lists
dramatic anticipation, structured unpredictability and adaptive dramatic pacing as core.

Sources:
- https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf
- https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ReplayableCooperativeGameDesign_Left4Dead.pdf
- https://developer.valvesoftware.com/wiki/L4D2_Director_Scripts

## Short odds: game feel

Jonasson and Purho's talk "Juice it or lose it" (2012) turns a plain Breakout clone into an
exciting one with flash, shake, particles and sound alone. Hit-stop is a freeze of a few
frames, 50 to 100 ms, on contact. Feedback works best in tiers, small, medium and large, with
settings for shake and flashing.

Sources:
- https://en.wikipedia.org/wiki/Game_feel
- https://arxiv.org/pdf/2011.09201
- https://gamedeveloper.com/design/6-mistakes-that-ll-drain-the-juice-out-of-your-game

## The source principles

The six principles summary: simple rules, illusion of control,
frequency of the game, short odds, near wins and size of winnings. This skill keeps the
emotion of each and drops the deception; see the guardrails in `SKILL.md`.
