# Through Ball

A daily football passing puzzle. Everyone gets the same pitch each day: thread passes between defenders and score in as few moves as possible. Three lives, one puzzle a day, shareable emoji result.

- Single static `index.html`, no build step, no server.
- Puzzles are generated from the day number with a seeded RNG, so every visitor gets the same board. Par is computed with a breadth-first search, and each board has at most three optimal routes.
- Par rotates 4 → 5 → 6 through the days.
- Stats and streaks are stored in `localStorage` on the player's device.

Live: https://mayurjp.github.io/through-ball/
