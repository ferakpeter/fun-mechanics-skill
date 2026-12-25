---
name: fun-mechanics
description: Audit a game against six reward-psychology principles (simple rules, illusion of control, frequency, short odds, near wins, size of winnings), check supporting mechanics (curiosity, visible goals, useful failure, interdependence, comebacks, identity, scarcity, lasting consequences), and propose ranked improvements. Use when asked to make a game more fun, more exciting, more motivating or "stickier", to review its reward loops, loot, pacing, feedback, progression or co-op play, or to plan gameplay improvements.
---

# Fun mechanics

Six principles are often used to explain why a slot machine is hard to walk away from. Each
one aims at a real emotion: mastery, agency, momentum, suspense, hope and the thrill of the
jackpot. A game can give players the same emotions honestly, from skill and choice, without
the deception or compulsion. This skill turns the principles into mechanics, audits a game
against them and ranks what to change.

The principles are design heuristics, not laws. `references/research.md` has the sources and
shows where the evidence is weak or contested. Read it before you use research to justify a
proposal.

## Tone first

Settle what the game wants the player to feel before you score or propose anything. The six
principles come from the casino, and taken at face value they push every game toward a party:
banners, streaks, jackpots, more loot. That suits an arcade game and ruins a survival, horror
or simulation game, where the fun is dread, scarcity and relief.

1. Write the fantasy in one sentence, in the owner's words ("a few people, short of everything,
   trying to live until morning"). Ask when the docs don't say it.
2. Name the feelings it wants and the ones it must not cause. Fear and scarcity are lost to
   feeling rich, safe or celebrated.
3. List how the game already tells players what happens: feed, notes, sounds, chat, markers.
   New feedback goes through those, at their volume, or replaces something.
4. Read what the owner has already turned down or corrected. A past "that is too easy" outranks
   any principle here.

Then translate each principle into that tone:

| Principle | In an arcade game | In a survival or horror game |
|---|---|---|
| Simple rules | show odds, history, boss health | show what a person there could see or hear; the rest is found out by trying |
| Control | pick one of three rewards | take one, and lose the other for good |
| Frequency | rewards every few seconds | quiet, dread, a burst, then relief; the calm is content |
| Short odds | hit-stop and shake on your own blows | shake and sound for what threatens you, not for your power |
| Near wins | call out the close call as it happens | tell it afterwards, in the end report |
| Winnings | banner, light, jackpot sound | a plain line; the find matters because everything else is short |

"Show no odds" is honest. Showing false odds is not. A game may keep its rules quiet for the
sake of tension, as long as nothing it does say is untrue.

## The six principles as mechanics

Each principle is given as what the casino does, the emotion behind it, the honest
mechanic that gives that emotion, and the line not to cross.

### 1. Simple rules: easy to learn, deep to master

- **Casino:** rules learnt in a minute. Roulette shows the numbers that won most often, so
  the player feels a pattern is there to read.
- **Emotion:** "I get this, I can win this." Competence, early and often.
- **Mechanics:**
  - The core verb is one input. Everything else is layered on later and taught by use.
  - Show the player true information they can act on: what the next wave is, what a site
    holds, what killed them, their best run. Real history and real forecasts, never
    invented patterns.
  - Every number that stays on screen informs a decision the player makes.
  - Keep the rules simple and the outcome uncertain. An easy, lopsided win feels competent
    but tends to be less fun than a close one.
- **Line:** never show history that implies a pattern in independent random draws.

### 2. Illusion of control becomes real control

- **Casino:** a stop button on a reel that is already decided. Picking numbers.
- **Emotion:** agency. "My choice made this happen."
- **Mechanics:**
  - Give the player the choice at the moment of chance: pick one of three rewards, reroll
    at a price, choose which door, which chest, which risk. Keep the options few, and
    different enough to matter.
  - Let skill change the odds visibly: a well-timed action raises the chance of a better
    result, and the game says so.
  - Make the player perform the reveal: hold to open, crack the case. A ritual tied to a
    real choice or real risk (standing still while exposed) is honest.
- **Line:** a button must change something. A press that only feels like control is the
  casino's version.

### 3. Frequency: short loops, with rests between them

- **Casino:** rounds that follow at once; auto-play, banned in places.
- **Emotion:** momentum, flow. There is always a next thing.
- **Mechanics:**
  - Nest loops: a reward every few seconds (kills, pickups), a choice every minute
    (shop, level, find), a goal every few minutes (a boss, a site, a wave milestone). These
    periods are starting points; tune them by playtest.
  - Pace in build-up, peak and relax (Valve's AI Director). Rest is part of the rhythm and
    makes the next peak land.
  - Remove dead time: waits, walking with nothing to decide, menus between rounds.
- **Line:** no auto-play that keeps a session going without the player, no punishment for
  stopping, and natural stop points (the end of a run, a wave, a break).

### 4. Short odds: the result lands fast

- **Casino:** scratch cards and slots, where the result comes seconds after the bet.
- **Emotion:** suspense resolved quickly. Cause and effect feel tight.
- **Mechanics:**
  - Every action starts to answer in under 100 ms, and faster still in games of fast aim:
    hit flash, sound, number, hit-stop, shake ("game feel", "juice").
  - Scale the feedback to how big the event was, and tie the strongest to success. Too much
    can be as bad as none: it can hide what caused what.
  - A risk taken is resolved within seconds: the search finishes, the chest opens, the
    shot lands.
  - Delay only to build a reveal (a short drumroll before a rare drop), never to stall.
- **Line:** never dress up a loss as a win, and give players settings to turn down shake and
  flashing.

### 5. Near wins: show how close it was, truthfully

- **Casino:** reels that stop one symbol from the jackpot, placed there on purpose.
- **Emotion:** hope. "Next time."
- **Mechanics:**
  - Show progress to the next tier: a meter one kill from full, a site one search from its
    next tier, a boss on its last sliver, the wave they nearly survived.
  - Say what would have closed the gap. A near miss also frustrates, so it needs a next step.
  - Close calls the player lived through: a clutch revive, a kill on 1 HP, a base saved at
    5%. They are the stories players retell. Say them at once in a loud game, at the end in a
    tense one: a team one hit from losing does not need to be told that it was exciting.
  - Pity timers and bad-luck protection: a streak of poor finds raises the odds of a good
    one, so a bad run has an end. Any odds shown include the raise.
- **Line:** a near win must be real. Never stage a fake "almost" in a random draw. In a
  game of skill a near miss is feedback that points at improvement.

### 6. Size of winnings: a stake and a jackpot

- **Casino:** a small bet against a huge prize.
- **Emotion:** the dream of the big one; risk taken for it.
- **Mechanics:**
  - Put the jackpot on top of dependable rewards, never in their place. When half the draws or
    more gave nothing, players in one study preferred a fixed reward.
  - A rare outcome that changes a run: a legendary, an evolution, a build that snowballs.
    Players remember the run where it happened.
  - The size of the reward grows with the risk chosen: far, guarded, noisy, timed. Let the
    player choose to wager (health, time, gold, safety) for more.
  - Mark the big win in proportion to the game's tone: its own sound and light in an arcade
    game, one line in the feed in a quiet one. Check first what the game already announces.
- **Line:** no real-money stakes and no prizes for sale. The wager is in-game only.

## Eight supporting mechanics

The six principles come from the casino, so they leave out much of what games do well, such as
learning, teamwork, self-expression and fear. These mechanics fill some of the gaps. Use the ones
that fit the game; no game needs them all.

### Curiosity: a question the player wants answered

- **Emotion:** "What is in there?"
- **Mechanics:** show part of the answer: a silhouette on the map, a locked door with light
  behind it, an item whose use is not yet clear. Let items combine in ways the player can
  discover. Give enough clues that the player believes the answer can be found.
- **Line:** every question has an answer in the game. Never sell the answer.

### Visible goals: the last stretch pulls

- **Emotion:** drive. "Almost there."
- **Mechanics:** show the distance to the next goal, and split a long goal into steps. Effort
  tends to drop just after a reward, so have the next goal in sight, unless the pacing calls
  for a rest.
- **Line:** the bar tells the truth. No invented head start, no bar that slows near the end,
  no progress lost for staying away.

### Useful failure: losing teaches something

- **Emotion:** determination. "I know what to do now."
- **Mechanics:** show what killed the player and what could have been done. Make the retry
  quick. Match what is lost to the audience: a checkpoint for some, a whole run for others, or
  let the player choose.
- **Line:** the player could have seen every death coming, and there is no paid way out of one.

### Interdependence: the team needs each player

- **Emotion:** belonging. "We did that."
- **Mechanics:** give players different roles, information or tools that only work together:
  one marks, one strikes; one holds the door, one carries. Vary who depends on whom, and when.
- **Line:** no player is left with nothing to do, and no guilt for logging off. Test it with
  strangers as well as friends.

### Comebacks: behind, but not out

- **Emotion:** hope with a fight in it.
- **Mechanics:** give the trailing player an opportunity they must use well, such as a riskier
  route or a stronger tool, and let them choose when to use it. Make it part of the rules
  from the start.
- **Line:** a comeback is possible, never guaranteed. Do not take control away from any
  player, and do not hide the help in a competitive game.

### Identity: this one is mine

- **Emotion:** attachment, pride.
- **Mechanics:** let players shape a character, base or build they recognise as their own, in
  looks and in play style. Show it at the big moments, and to the team.
- **Line:** no pressure to buy looks, and no strength for sale.

### Scarcity: every find is also a loss

- **Emotion:** weight. "I can't have both."
- **Mechanics:** let a choice close the other door: take one weapon and the other is gone, heal
  now or carry the medkit further. Make the desperate option cost something the player can feel,
  such as noise or time in the open, and let it often come up empty.
- **Line:** check that the "choice" does not quietly add supply. If the option not taken goes to
  a teammate, two finds came out of one, and the game got easier.

### Lasting consequences: a mistake that stays with you

- **Emotion:** fear of the next one, and relief when it is mended.
- **Mechanics:** a setback that outlives the moment, such as a wound that keeps part of your
  health until it is treated. Give an existing resource a second use as the cure, so it has to
  be rationed.
- **Line:** cap it, always leave a way out, and scale it with the difficulty. Measure that a
  team already losing is pressed and not finished: a death spiral is no fun in any tone.
  "Measuring with bots" below says how.

Treat points, levels and leaderboards with care. They can make players do more without making
them enjoy it more. Use them to report something the player already cares about.

## The guardrails

Apply them to every proposal:

1. **Honest odds.** Every random draw shown is the real draw, and any odds shown are the real
   odds. No fake near misses.
2. **Skill and choice over chance.** Chance feeds decisions; it does not replace them.
3. **Stop points.** A session can end cleanly, and stopping costs nothing.
4. **No compulsion loops.** No daily-login pressure, no fear of missing out and no
   auto-play that keeps a session going without the player.
5. **Fun for the group.** In co-op, tell the team what changes what they do next. Tell the rest
   (what killed you, what you picked, that you found nothing) only to the player concerned.

## Auditing a game

1. **Ground.** Read the project's own rules first (`CLAUDE.md`, the design docs). Settle the
   tone ("Tone first"). Find where the game decides what happens and where it shows it.
2. **Map the loops.** List the core loop (seconds), the mid loop (minutes) and the long loop
   (a session). Mark each reward, choice, random draw and wait on them, with its period.
3. **Score each principle 0 to 3:** 0 is absent or crosses the line, 1 is weak, 2 is solid, 3
   is a strength. Say which kind of 0 it is. For each principle, write what the game already
   does, with file references, and what is missing. Most mature games score high on some; look
   for improvements in the gaps. Then note which supporting mechanics the game uses and which
   would suit it. Do not score them.
4. **Propose.** For each gap, write a change: the principle or supporting mechanic, the
   emotion it adds, what changes, where it goes in the code, and how a test or playtest
   checks it. Then try to break it: remove it, push it to the extreme, and imagine its
   hundredth repeat. Name the result that would prove it wrong, and drop it if it only works
   by hiding something.
5. **Rank by impact.** Impact is how often a player meets it times how strongly they feel
   it, divided by the cost to build and balance. Check the guardrails. Prefer changes
   that sharpen a moment players already have before new systems. Sharper is not louder:
   often it means a higher price, or less said.
6. **Respect the design.** A game's pillars come first. A proposal that breaks a stated
   pillar (pace, readability, tone, risk for reward) is dropped or reshaped.
   - Read the proposals together, not one by one. Ten small celebrations make a loud game.
   - For each, ask: does it make the player richer, safer or more applauded? In a tense game,
     turn it round until it costs something, or drop it.
   - Use words from the game's world. "Search deeper" belongs there; "push your luck",
     "jackpot" and odds in percent belong to the casino.
   - Count what it adds to the screen and the feed in a busy minute, not in a demo.
7. **Report.** Give the ranked table, the top proposals in detail, and which ones to build
   first. Build only after the owner agrees, unless the request already said to.

## Measuring with bots

Bots show whether a change breaks the balance. They cannot show whether it is fun or
frightening; only people can.

- Teach the bots the whole change first: use the new option, pay for the cure, and sometimes
  let a choice run out, so that path is played too.
- Put survival before greed in what they do. A bot that searches for loot while its team is
  being overrun makes the change look harsher than it is.
- Play the same seeds with the change, without it, and on the main branch. Single games are too
  noisy to judge by, and some seeds are lost before the change too.
- Compare how far each game got as well as who won. A seed lost either way can still be lost
  much sooner.
- Look at the other goals too, such as the escape or a rescue: a lasting cost can break them
  while the average hardly moves. Trace a failed game before you blame a rule.
- Measure again after the last change to the rules or the bots, or say that the numbers are older.

## Output template

Start with the tone in one sentence, then what you would remove, then the table.

| # | Change | Principle or mechanic | Emotion | Reach x strength | Cost | Impact |
|---|---|---|---|---|---|---|
| 1 | ... | near wins | hope | every wave x strong | small | high |

Then, per proposal: what the player sees, what the code does, how it is checked, what result
would prove it wrong, and the guardrail it could trip and why it does not.
