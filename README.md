# Lutte suisse

A Swiss wrestling (Schwingen) game in the browser: throw your opponent flat on his back in the sawdust ring.

> **Status:** prototype, runs locally.

## Run it locally

Needs Docker.

```bash
docker build -t lutte-suisse . && docker run --rm -p 127.0.0.1:8003:8080 lutte-suisse   # http://127.0.0.1:8003
```

## The game

A live fight: you are the wrestler on the left, Kari the one on the right. Two buttons:

| Button | Keys | When |
|---|---|---|
| Abwehr (block) | ← or A | When Kari flashes red, he is about to attack. Block in time and he is dizzy for a second. Too early leaves you stuck for a moment |
| Angriff (attack) | →, D or space | While he is dizzy, each attack pushes him hard. At other times it barely moves him, and during his wind-up it walks into his attack |

Attacks cost stamina, which comes back over time. Each block makes Kari's next wind-up shorter. Push the balance all the way to his side to throw him flat on his back. After 60 seconds without a throw, the fight is a draw (gestellt).

## Architecture

One HTML page with its script, served by nginx: no backend, no database, no build step. The game runs in the player's browser, so the server only sends files: about 15 MiB of memory.
