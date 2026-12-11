# TAG! — Building Chase

A browser game of tag inside a giant building. You're one player; everyone else is a bot.

**Play:** https://airaghavan.github.io/VN_TAG_GAME/

## Setup options
- **Number of players** (2–20, including you)
- **Number of taggers** (how many are "IT" at once)
- **Timer per level** in minutes (default 2)
- **Starting role**: Random, Runner, or Tagger
- **Game speed**: Slow, Normal, or Fast

## Rules
- **Tagger (IT):** touch a runner to tag them. They become IT and you become a runner.
- **Runner:** stay away from whoever is IT. No tag-backs for 2 seconds.
- Taggers wait 3 seconds at the start so runners can scatter.
- When the timer runs out, whoever spent the **least time as IT** wins the level and gets the most points.

Every level builds a **new random layout** (rooms, malls, atriums, offices or a maze) in a **new colour**, and the bots get a little faster.

## Controls
- Move: `WASD` / arrow keys, or drag on a touch screen
- Dash: `Space` / `Shift`, or the DASH button
- Pause: `Esc` / `P`

Red arrows at the screen edge point to taggers; the minimap (top right) shows the whole building.

Single file (`index.html`), no build step.
