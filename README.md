# Daily Dash

A one-thumb runner for the phone browser. There's a new course every day, the same one for everyone, and you race the ghosts of earlier runs.

**Play:** https://vijayprabhu.github.io/daily-dash/

## How to play
- **Hold the left side** (the JUMP button) to jump. Hold longer to jump higher.
- **Tap the right side** (the DASH button), or swipe right, to dash. A dash smashes glass walls and carries you over wide gaps.
- Keyboard: Space / ↑ to jump, D / → / Shift to dash, Enter to start, R to retry.

## Ghosts
- Your best run on each course is saved in your browser and races with you.
- After a run, **Copy "beat my ghost" link** gives you a link that holds your exact run. Whoever opens it races your ghost on that day's course.
- Until there's a global ghost pool, the practice rivals are bots. They play the course like a person would, and the game picks the 3 that are just faster than your best.

## How it works
- The whole game is one static file, `index.html`: plain HTML, canvas and JavaScript, with no build step and no dependencies.
- The course is generated from the date with a seeded random number generator.
- A ghost is just its inputs (jump, release and dash, each with a frame number). It's replayed through the same fixed-step simulation, so it reproduces the run exactly.
- Best times and streaks are stored in `localStorage` on the device.

Run it locally with `python3 -m http.server 8000`, or open `index.html` directly.

