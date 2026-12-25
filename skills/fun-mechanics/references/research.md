# Research notes

The evidence behind the six principles and the supporting mechanics, and where it is weak.
Much of the near-miss and illusion-of-control evidence comes from casino gaming and lottery
tasks, not video games. Most of the video-game experiments test one game each, so treat them
as reasons to run a playtest, not as proof.

## Sabotage test: what survives

Each principle was turned into an assumption that could fail, then inverted or pushed to an
extreme and checked against published studies. This is a literature check, not an
experiment on a game.

| Principle | Sabotage | Result | What the skill does about it |
|---|---|---|---|
| Simple rules | Make competence the only goal: easy, lopsided wins | **Weakened.** Closer games were enjoyed more than lopsided wins, although lopsided wins felt more competent | Simple rules, uncertain outcomes |
| Illusion of control | Offer a choice that changes nothing | **Fails as an illusion.** In 17 experiments, choice rarely raised the expected odds unless it really changed them | Only real choices count |
| Frequency | Keep adding rewards and choices | **Unproven.** No study found here sets an ideal cadence | Loop periods are starting points to tune |
| Short odds | Turn feedback up to the extreme | **Breaks.** No juice and extreme juice both did worse than medium and high | Clear, graded feedback with a ceiling |
| Near wins | Stage near misses, or repeat them | **Contested.** They raise the reported urge to play, and frustration; effects on actual persistence often fail to replicate | Real ones only, pointing at something to improve |
| Size of winnings | Widen the gap between small and big rewards | **Breaks.** Players preferred a fixed reward once half the draws or more paid nothing | The jackpot sits on top of dependable rewards |

## Motivation: Self-Determination Theory

Ryan, Rigby and Przybylski (2006), "The Motivational Pull of Video Games", link enjoyment
and well-being after play to how much a game satisfies three needs: competence, autonomy
and relatedness. The related measure is the Player Experience of Need Satisfaction (PENS).
Tyack and Mekler (2024) reviewed 259 papers and found that most apply the theory
superficially.

- Simple rules and clear feedback can feed competence.
- Real choice at the moment of chance can feed autonomy.
- Shared rewards and visible team moments can feed relatedness.

These three links are this skill's reading of the theory, not findings of the papers.

Against it:

- Abuhamdeh, Csikszentmihalyi and Jalal (2015): uncertain outcomes were more enjoyable,
  through suspense, even when lopsided wins felt more competent.
- Cutting and colleagues (2023, n = 311) and Deterding and Cutting (2023, n = 309): the
  balance of difficulty and skill did not measurably change engagement. A "perfect"
  difficulty curve is not a guarantee of fun.
- Deci, Koestner and Ryan (1999), 128 studies: expected, tangible rewards reduced the free
  choice to carry on with a task, and positive feedback increased it. Those were mostly
  rewards from outside the task, so applying this to in-game loot is an inference. The size
  of the effect is still argued over.

Sources:
- https://link.springer.com/article/10.1007/s11031-006-9051-8
- https://selfdeterminationtheory.org/player-experience-of-needs-satisfaction-pens/
- https://arxiv.org/html/2405.12639v1
- https://doi.org/10.1007/s11031-014-9425-2
- https://pmc.ncbi.nlm.nih.gov/articles/PMC9890114/
- https://doi.org/10.1145/3611065
- https://pubmed.ncbi.nlm.nih.gov/10589297/

## Choice and control

- Klusowski, Small and Simmons (2021), 17 experiments, N = 10,825: choice rarely made people
  feel likelier to win unless it did make them likelier to win. This contradicts the classic
  lottery-ticket finding (Langer, 1975).
- Choice overload is not a law. Scheibehenne, Greifeneder and Todd (2010) found a mean effect
  near zero across 50 experiments, with large differences between them. Offer a few options
  because they are quick to compare, not because more is always worse.

Sources:
- https://faculty.wharton.upenn.edu/wp-content/uploads/2016/11/36-Klusowski-Small-Simmons-2021.pdf
- https://edoc.unibas.ch/20586

## Variable rewards and near misses

- Kao (2012), a Princeton master's thesis with 1,459 online participants: rewards of 5 to 15
  points were chosen more often than a fixed 10. The preference vanished when rewards were
  spread evenly from 0 to 20, and reversed when they were either 0 or 20, or 0 or 50.
- Clark and colleagues (2009), on a simplified slot machine: near misses were less pleasant
  than full misses but raised the desire to play, only when the player had set up the bet.
- Larche, Musielak and Dixon (2017), 60 Candy Crush players: near misses were more arousing
  than other losses by heart rate and self-report, though not by skin conductance. They
  were the most frustrating outcome and gave the strongest urge to continue. The study
  measured the urge, not whether players carried on.
- Pisklak, Yong and Spetch (2020) reviewed the slot-machine evidence, found it inconsistent,
  and found no effect on persistence in their own tests with pigeons and people.
- Finserås and colleagues (2019), 40 people playing a cycling video game: narrow losses were
  more boring and less exciting than big wins. That compares a loss with a win, so it does
  not show whether a near miss beats an ordinary loss.
- Critics of exploitative design call the near miss an illusory reward when it is paired with
  random payouts, and argue that the harm does not depend on the business model.

This skill's position is a design judgement: in a game of skill a true near miss is useful
feedback, and a staged one is deception. No study was found here that tests whether pity
timers make a game more fun; they are included to limit bad streaks.

Sources:
- https://www.cs.princeton.edu/techreports/2012/931.pdf
- https://pmc.ncbi.nlm.nih.gov/articles/PMC2658737/
- https://pmc.ncbi.nlm.nih.gov/articles/PMC5445157/
- https://pmc.ncbi.nlm.nih.gov/articles/PMC7214505/
- https://link.springer.com/article/10.1007/s11469-019-00070-9
- https://www.gamedeveloper.com/design/exploitative-game-design-beyond-the-f2p-debate

## Frequency: the reward cadence of the survivors genre

One analyst estimates that Vampire Survivors can give an upgrade about every 23 seconds. That
is the number of upgrade tiers spread over a 30-minute run, not a measurement of play. The
same analyst compares its chests to slot machines. Dave Crooks, co-founder of Dodge Roll,
makes the same comparison and worries that the genre is turning "cash-grabby" (interview with
Polygon, reported by Kotaku). One popular game shows that a fast cadence can work, not that it
is the cause of the fun.

Source:
- https://jboger.substack.com/p/the-secret-sauce-of-vampire-survivors

## Pacing: build-up, peak, relax

Valve's AI Director in Left 4 Dead tracks each survivor's intensity and cycles through
build-up, peak and relax. The full threat runs through build-up and for 3 to 5 seconds after
the peak. The relax period lasts 30 to 45 seconds, or until the team has moved far enough on,
and has no mobs. Bosses ignore the cycle. The Director changes the pacing, not the
difficulty. This is strong practice from a shipped game, not a controlled test.

Sources:
- https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf
- https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ReplayableCooperativeGameDesign_Left4Dead.pdf

## Short odds: game feel

- Jonasson and Purho's talk "Juice it or lose it" (2012) shows the craft on a plain Breakout
  clone. Pichlmair and Johansen survey game-feel techniques, hit-stop among them.
- Kao (2020, N = 3,018): an action RPG with no juice or extreme juice gave less play time,
  enjoyment, motivation and performance than one with medium or high juice.
- Kao and colleagues (2024, n = 1,699): feedback tied to success raised curiosity and
  competence. Amplified feedback lowered them, perhaps because it hid cause and effect.
- 100 ms is a rule of thumb, and a ceiling, not a target. Delay can hurt aiming at fast
  targets from about 50 ms, while slower targets tolerate about 150 ms (work cited by Liu and
  colleagues, 2021).
- There is no agreed length for hit-stop. In one small study (about 16 players, in VR)
  comfortable hit-stops averaged 0.37 to 0.39 seconds and turned unpleasant near 0.55. Tune it
  to the pace of the game.

Sources:
- https://www.youtube.com/watch?v=Fy0aCDmgnxg
- https://arxiv.org/pdf/2011.09201
- https://doi.org/10.1016/j.entcom.2020.100359
- https://doi.org/10.1145/3613904.3642656
- https://web.cs.wpi.edu/~claypool/papers/csgo-net-local-21/paper.pdf
- https://scitepress.org/publishedPapers/2024/124614/pdf/index.html

## Supporting mechanics

The same sabotage question applies: what would make each one fail?

| Mechanic | Evidence for it | What weakens it |
|---|---|---|
| Curiosity | Kao and colleagues (2024, n = 1,699): curiosity was the strongest predictor of enjoyment and the only one of play time. Tang and Kirman (2024), a survey of 482 players: they favour a balance of uncertainty and expected reward | The first tested action feedback, not exploration. The second is self-report |
| Visible goals | Kivetz, Urminsky and Zheng (2006): effort rose near a reward and dropped just after it. Nunes and Drèze (2006): a head start raised completion | Both studied reward schemes such as loyalty cards, not games. The head start worked even when it was an illusion, which is why the skill forbids inventing one |
| Useful failure | Foch and Kirman (2021), 244 players: failure is valued as a chance to learn, as a social moment and for its emotion | Players described failures they liked. In a 72-person platformer study (2021), respawn rules had mixed effects and suited different player types |
| Interdependence | Harris and Hancock (2019), two studies: different roles and tighter dependence can raise the sense of connection | One prototype game. Not shown to hold for strangers online |
| Comebacks | Gonçalves and colleagues (2024): players accepted help that made a comeback possible but not certain, and disliked losing control | Eight pairs playing one racing prototype |
| Identity | Birk and colleagues (2016), 126 players: identifying with the avatar went with more enjoyment, effort and time played | One endless runner. Identification was measured, so cause is less certain |

- Points, levels and leaderboards: Mekler and colleagues (2017) found that they raised the
  amount of work done in an image-tagging task, but not competence or intrinsic motivation.
- Players differ. Hamari and Tuunanen (2014) merged earlier player typologies into seven
  dimensions, among them achievement, exploration, sociability, domination and immersion. Ask
  who the game is for before choosing a mechanic.
- The concrete examples and the lines in `SKILL.md` are design judgement, not findings.

Sources:
- https://doi.org/10.1145/3613904.3642656
- https://eprints.whiterose.ac.uk/210197/
- https://business.columbia.edu/sites/default/files-efs/pubfiles/1200/goalgradient.pdf
- https://doi.org/10.1086/500480
- https://eprints.whiterose.ac.uk/176162/
- https://doi.org/10.1109/cog52621.2021.9618894
- https://doi.org/10.1145/3290605.3300239
- https://techandpeople.github.io/downloads/2024_chi_balancing.pdf
- https://doi.org/10.1145/2858036.2858062
- https://glassmanlab.seas.harvard.edu/annotated_works/mekler17.pdf
- https://todigra.org/index.php/todigra/article/view/1697

## Field notes

What happened when the skill was used on a real game. One case each, so evidence of how the
skill goes wrong, not of what players in general like.

### A co-op wave defense with a survival theme (2026)

The first pass followed the skill to the letter: a jackpot banner and light column, find
colours, a kill streak, a boss health bar, hit-stop, live close-call notes, a choice of two
weapons with the other left for the team, and "push your luck" with its odds on the prompt. All
of it was honest and tested. The owner liked the intentions and turned down the tone: the game is
meant to be hard survival with fear and scarce resources, and it already told the team
everything. They had also said earlier that the double loot was too easy.

| First version | What was wrong | After |
|---|---|---|
| choice of two, other left for the team | two weapons from one find | the other is lost |
| push your luck, better odds, odds shown | a slot machine, and more loot | search deeper: loud, no bonus, often nothing |
| close calls noted live | noise in a feed already full | two lines in the end report |
| shake and hit-stop on the player's blows | celebrates power | shake only for what threatens the player |
| banner, streak, boss bar, find colours | takes the fear out | removed |
| no lasting cost for going down | nothing to be afraid of | wounds that a medkit treats |

Lessons, now in `SKILL.md`: settle the tone first; look at what is already announced; a choice
needs a real loss; judge the proposals as a set; removing is a result too.

Measured with bots over 12 hard games of 12 waves: 8.5 waves held before the change, 8.4 with
everything but the wounds, 7.2 with them. A first look at single games suggested a collapse; it
was mostly noise. Lowering the cap from three wounds to two did not help (6.8). The bots' order
of actions changed a little after these runs, and the 12 games were not played again.

What the late checks added:

- On the easy setting, which has no wounds, bots failed the radio rescue in 2 of 4 games. A trace
  showed the callers killed on the way, not stuck. After the deeper search was moved below
  defending, reviving and the rescue in the bots' order, 7 of 8 games got someone out (main
  branch: 8 of 8).
- The long mixed run lost four games. The main branch lost three of the same four, but two of
  them in waves 9 and 12, where the new version fell in wave 5. "Main loses it too" was true and
  hid a real cost.
- Two older tests assumed full health after a revive. A lasting cost breaks assumptions like
  that all over a game, so search for them.

Not shown yet: that players find the second version more fun. It was judged by its owner's brief
and by bots, not by a playtest with people.

## The source principles

The six principles are simple rules, illusion of control, frequency of the game, short odds,
near wins and size of winnings. They come from a summary of how casino gaming causes harm, not
from a theory of game design. This skill keeps the emotion of each and drops the deception;
see the guardrails in `SKILL.md`.
