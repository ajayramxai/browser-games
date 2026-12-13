# Inkland — Build Prompt

An original territory-capture arcade game for the browser, in the same genre as Paper.io / Splix.io, but with its own name, look and mechanics. It is not a copy of either game.

---

## 1. Research summary (what the genre gets right and wrong)

**Core loop players love**
- You own a small patch of land. Leaving it draws a trail. Close the loop back on your land and everything inside becomes yours.
- Anyone who touches your trail while you're outside kills you. Touching your own trail also kills you.
- Easy to learn in 5 seconds, tense every second you are outside your land. "One more round" loop.

**What players complain about (Paper.io 2 reviews, app stores, io-game wikis)**
1. Too many ads, and ads break the flow between rounds.
2. Lag and sluggish, imprecise movement. Controls feel rigid.
3. Bots feel rigged: they appear out of nowhere and cut you instantly, with no warning.
4. Nothing to do except draw loops. No skill expression beyond "small safe squares".
5. Annoying music and bonus sounds.
6. Deaths feel unfair because you can't see the threat coming (off-screen enemies).

**What Inkland does better**
| Problem | Inkland fix |
|---|---|
| Ads / interruptions | None. Instant restart with R or one tap. |
| Rigid controls | Smooth analogue steering (mouse, touch joystick, WASD/arrows) with a capped turn rate so it feels precise, not twitchy. 60 fps canvas. |
| Unfair, invisible deaths | Danger system: your trail glows red and the screen edge pulses when an enemy gets close to it. Off-screen arrows point at nearby threats. |
| Rigged bots | Bots follow the same rules as you, with readable personalities (Cautious, Greedy, Hunter). They make mistakes and retreat when threatened. |
| No skill expression | Ink Dash (boost meter), Combo multiplier for fast repeat captures, power-ups, and a head-on collision rule that rewards staying near home. |
| No goal | 3-minute rounds with a final ranking, or instant win at 50% of the map. Best score saved locally. |
| Bad audio | Short, soft synthesized blips (no files), off by default, toggle with M. |

---

## 2. The detailed build prompt

> Build **Inkland**, a single-file HTML5 canvas game (no external assets except Google Fonts). It must run at 60 fps on a laptop and a phone.
>
> **World**
> - Square grid of 140 × 140 cells. Each cell is owned by nobody or by one player. A separate layer stores trail cells.
> - Background: a light graph-paper board. Territories are flat riso-print colours with a darker "extruded" lower edge so they look like layered paper cut-outs.
> - The map border is a solid wall: players slide along it and do not die.
>
> **Players**
> - 1 human + 9 bots (Chill: 6 bots, Brutal: 12 bots and faster, more aggressive hunters).
> - Each spawns with a round patch of radius 3 cells.
> - Movement is continuous (cells per second) with a max turn rate. Trails are rasterised so they never leave diagonal gaps.
>
> **Rules**
> 1. Outside your land you leave a trail. Re-entering your land claims the trail plus every cell it encloses (flood fill from the map edge; anything unreachable becomes yours). Enemy land inside the loop is stolen.
> 2. Any player whose head touches your trail kills you. You touching your own trail kills you.
> 3. Head-on collision: if one player is on their own land, the other dies; if both are outside, both die.
> 4. A player whose land is completely stolen dies.
> 5. On death all land and trail of that player is released. Bots respawn after 2.5 s in an empty area.
>
> **New mechanics**
> - **Ink Dash**: hold Space / Shift (or the Dash button on mobile) for 1.7× speed. Drains a meter; the meter refills when you capture land.
> - **Combo**: capturing again within 5 seconds raises a multiplier (×2, ×3 … ×5) that boosts points.
> - **Power-ups** float on the map: *Shield* (8 s; the next trail cut against you is blocked and only your trail is erased), *Splash* (instantly claims a radius-4 blob around you), *Ink* (refills the dash meter).
> - **Danger warning**: if any enemy head is within 7 cells of your trail, your trail turns red, the screen vignette pulses, and an arrow points to the enemy if it is off-screen. A "home" arrow points back to your land when you are far out.
>
> **Bots** (state machine, same rules as the player)
> - *Cautious*: short loops of 4–9 cells, retreats early.
> - *Greedy*: long loops of 9–20 cells, retreats late.
> - *Hunter*: makes medium loops but chases any enemy trail within 16 cells.
> - All bots: go out, turn 90°, travel sideways, turn back home. Abort and go home when an enemy is closer to their trail than they are to home. Look ahead and turn away from their own trail and walls.
>
> **HUD**
> - Top: round timer and your land %. Top-right: live top-5 leaderboard with colour chips. Top-left: kill feed.
> - Bottom-right: minimap of the whole board. Bottom-centre: dash meter and combo badge.
> - Floating "+2.4%" text on capture, particle burst, small screen shake on kills and on your death.
>
> **Screens**
> - Start screen: game title, name input, colour picker (8 colours), difficulty (Chill / Normal / Brutal), how-to-play in 3 lines, Play button.
> - Pause (P / Esc).
> - End screen: rank, land %, kills, best combo, time survived, best score, Play again.
>
> **Controls**
> - Mouse: steer towards the cursor. Keyboard: WASD / arrows (8-way). Touch: drag anywhere to steer (virtual joystick), Dash button bottom-left.
>
> **Quality bar**
> - No jank: territory is pre-rendered to an offscreen canvas and only redrawn when ownership changes.
> - Works at 400 px phone width. Respects prefers-reduced-motion (no screen shake).
> - localStorage wrapped in try/catch.
