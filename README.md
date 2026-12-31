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
| Kurz | ↑ or W | Kari announces a Kurz, a pull at your shoulders |
| Brienzer (Brienz in French) | ↓ or S | Kari announces a Brienzer, which goes for your legs |
| Übersprung (saut croisé in French) | →, D or space | The counter-throw, while he is dizzy after your counter. At other times it barely moves him, and during his wind-up it walks into his attack |

- A block in the last third of his wind-up is perfect: he stays dizzy longer.
- Blocking the wrong side lets his attack through. Blocking before he winds up leaves you stuck for a moment.
- After 12 seconds, he sometimes fakes: he switches to the other throw part-way through. Blocking before it settles leaves you stuck.
- Each block makes his next wind-up shorter. Attacks cost stamina, which comes back over time.

Three levels, chosen on the start screen and remembered:

| Level | Kari's wind-up | Fakes |
|---|---|---|
| Easy | 1.5 s, down to 0.95 s | after 30 s, rarely |
| Normal | 0.9 s, down to 0.42 s | after 12 s |
| Hard | 0.65 s, down to 0.3 s | after 5 s, often |

Push the balance all the way to his side to throw him flat on his back. After 60 seconds without a throw, the fight is a draw (gestellt).

Kurz, Brienzer and Übersprung are three of the main Schwingen throws (the federation's manuals). Schwingen has no names for blocks, so the buttons are named after the throw you counter.

Sound: an alphorn tune, cowbells and fight sounds, all made in the browser with the Web Audio API (no audio files). The speaker button mutes it; on a computer, a slider next to it sets the volume. Both are remembered.

On a phone, pressing start hides the text, shows a closer view of the ring with bigger buttons, and asks for full screen (Android; iPhone Safari doesn't allow it for a page).

## Architecture

One HTML page with its script, served by nginx: no backend, no database, no build step. The game runs in the player's browser, so the server only sends files: about 15 MiB of memory.

## Online

At https://helvetigames.ch/lutte-suisse/, in the namespace `lutte-suisse` of the shared k3s server made with Terraform in [portfolio-infra](https://github.com/MartinSalm/portfolio-infra), which also holds the namespace and the Argo CD Application.

Every merge to `main` builds the image for ARM, publishes it on GHCR and commits its tag in [k8s/online](k8s/online). Argo CD, in the cluster, applies what changed. CI has no access to the cluster. The route removes `/lutte-suisse` before the request reaches the pod.
