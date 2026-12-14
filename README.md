# Bounty Waters

A make.fun bounty fishing game. You are a bounty fisherman: every fish carries
a bounty, and deeper water pays more but fights harder.

**Core loop:** Cast -> Wait -> Hook -> Reel -> Sell -> Upgrade -> Hunt legendaries.

- **Casting:** lock the oscillating power meter to pick a zone (Shallows, Reef,
  Trench, Abyss), then stop the accuracy meter in the gold for +15% bounty.
- **Waiting:** ignore the nibbles; strike only when the float plunges. Striking
  early scares the fish off.
- **Hookset:** 0.8 seconds to set the hook.
- **Reeling:** hold to reel, release for slack, and keep the tension indicator
  in the green zone. Green builds a combo up to 5x; red snaps the line or
  slips the hook after 1.5 seconds.
- **Progression:** 12 species from Rusty Tin Can to the make.fun Megalodon.
  The Bounty King only swims once every other species is in your journal.
  Spend Bounty Credits on rod power, line strength, bait quality and sonar,
  arm Glow Bait or a Bounty Lure, and clear the daily bounty board.

Single HTML file, canvas 2D, procedural Web Audio, no external assets.
Plays offline with mouse, touch, or Space. Progress saves in localStorage.
