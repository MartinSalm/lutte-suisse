# Lutte suisse

A Swiss wrestling game in the browser (Schwingen, lutte suisse, lotta svizzera): throw your opponent flat on his back in the sawdust ring. In French, German, Italian and English, French by default; the choice is shared with the other games on helvetigames.ch.

> **Status:** prototype, runs locally.

## Run it locally

Needs Docker.

```bash
docker build -t lutte-suisse . && docker run --rm -p 127.0.0.1:8003:8080 lutte-suisse   # http://127.0.0.1:8003
```

## The game

A live fight: you are the wrestler on the left, Kari the one on the right. Each holds the other's Zwilchhose (culotte, pantaloni di lotta): one hand on the Gurt, the belt at the back, the other on the Gestöss, the rolled hem of the leg.

| Button | Keys | When |
|---|---|---|
| Oben / En haut / Sopra / High | ↑ or W | Kari flashes red and a red ring shows on your shoulders |
| Unten / En bas / Sotto / Low | ↓ or S | Kari flashes red and a red ring shows on your knees |
| Angriff / Attaque / Attacco / Attack | →, D or space | While he is dizzy, after a block. At other times it barely moves him, and during his wind-up it walks into his attack |

- A block in the last third of his wind-up is perfect: he stays dizzy longer.
- Blocking the wrong side lets his attack through. Blocking before he winds up leaves you stuck for a moment.
- After 12 seconds, he sometimes fakes: the ring jumps to the other side part-way through. Blocking before it settles leaves you stuck.
- Each block makes his next wind-up shorter. Attacks cost stamina, which comes back over time.

Push the balance all the way to his side to throw him flat on his back. After 60 seconds without a throw, the fight is a draw (gestellt).

## Architecture

One HTML page with its script, served by nginx: no backend, no database, no build step. The game runs in the player's browser, so the server only sends files: about 15 MiB of memory.
