# Browser games

Three small, polished browser games I built with Claude Code. Each one is a single HTML file: no build step, no install,
no ads, no sign-up. They work on phone (touch) and desktop (keyboard and mouse).

**[▶ Play them here](https://ajayramxai.github.io/browser-games/)**

## Stop the Scroll

A 60-second video editing rhythm game. You have one minute of raw footage and a viewer with their thumb on the screen.
Clips slide along the timeline; hit **Cut**, **Text**, **Zoom** or **B-roll** (keys D F J K, or tap) as each one lands
on the red playhead. Every miss leaves a flaw in the reel, retention drops and viewers leave.

<p><img src="docs/stop-the-scroll.gif" width="280" alt="Stop the Scroll gameplay"></p>

- Retention meter, view counter and combo, with a "perfect edit" demo mode
- The phone preview reacts to every hit and miss, so you see the reel get better or worse
- Synthesised sound effects, no audio files
- Also live on my agency's website as a playable lead magnet: [achievercoachmedia.com/play](https://achievercoachmedia.com/play/)

**[▶ Play Stop the Scroll](https://ajayramxai.github.io/browser-games/stop-the-scroll/)**

## Inkland

An original territory-capture arcade game for the browser. Leave your land, draw a loop, get home: whatever you circle
becomes yours. Touch an enemy's trail to cut them; if anyone touches yours, you're out.

![Inkland start screen](docs/inkland.png)

- 60 fps canvas on a 140 × 140 grid with flood-fill capture, analogue steering and three difficulty levels (6, 9 or 12 rivals)
- Bots with readable personalities (cautious, greedy, hunter) that follow the same rules as you
- Fairer than the genre usually is: a danger warning when an enemy nears your trail, off-screen threat arrows and a "home" arrow
- Ink Dash boost, combo multiplier for quick repeat captures, and power-ups (shield, splash, ink)
- 3-minute rounds with a ranking, best score saved locally

It started from a design brief that studied what players love and hate about games in this genre, then turned each
complaint into a rule: [`docs/inkland-design.md`](docs/inkland-design.md).

**[▶ Play Inkland](https://ajayramxai.github.io/browser-games/inkland/)**

## Pulsebreak

A neon arena survival shooter. You are one ship in the dark; enemies pour in from every edge and every level asks for
more kills while everything gets faster and tougher. Clear a level, pick one of three upgrades, and face a boss every
five levels.

![Pulsebreak boss fight](docs/pulsebreak.png)

- Seven enemy types unlocked as you climb: drifters, weaving darters, splitters, shielded wardens you must flank, orbiting spinners, charging hunters and swarms
- A boss every five levels with ring bullets, aimed bursts, minion drops and a charge
- Fifteen upgrades in three rarity tiers: split shot, pierce, seekers, orbital blades, arc lightning, time dilation, aegis shield and more
- The Pulse: kills charge a shockwave that blasts everything around you and wipes enemy bullets; dash with invulnerability frames
- Hit-stop, screen shake, shattering enemies, combo counter, a grid that pulses on every kill
- Every sound and the music are synthesised in code; the music gets heavier with each level
- WASD + mouse on desktop; left-thumb stick and tap on phone; best level saved locally

**[▶ Play Pulsebreak](https://ajayramxai.github.io/browser-games/pulsebreak/)**

## Run locally

```bash
git clone https://github.com/ajayramxai/browser-games.git
cd browser-games
python3 -m http.server 8000   # then open http://localhost:8000
```

## Licence

MIT
