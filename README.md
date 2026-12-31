# Lutte suisse

A Swiss wrestling (Schwingen) game in the browser: throw your opponent flat on his back in the sawdust ring.

> **Status:** prototype, runs locally.

## Run it locally

Needs Docker.

```bash
docker build -t lutte-suisse . && docker run --rm -p 127.0.0.1:8003:8080 lutte-suisse   # http://127.0.0.1:8003
```

## The game

You are the wrestler on the left, Kari the one on the right. Each exchange, Kari shows the move he is preparing. Pick the attack that beats it:

| Move | Beats |
|---|---|
| Kurz | Hüfter |
| Hüfter | Brienzer |
| Brienzer | Kurz |
| Abwehr | Blocks most of an attack and gives back stamina |

Attacks cost stamina, and a tired wrestler hits less hard. Push the balance all the way to Kari's side to throw him. After 12 exchanges without a throw, the fight is a draw (gestellt). Buttons or keys 1 to 4, on a computer or a phone.

## Architecture

One HTML page with its script, served by nginx: no backend, no database, no build step. The game runs in the player's browser, so the server only sends files: about 15 MiB of memory.
