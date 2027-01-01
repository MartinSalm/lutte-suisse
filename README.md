# Lutte suisse

A Swiss wrestling game in the browser (Schwingen, lutte suisse, lotta svizzera): throw five opponents in a row flat on their back in the sawdust ring. In French, German, Italian and English, French by default; the choice is shared with the other games on helvetigames.ch.

> **Status:** prototype, runs locally.

## Run it locally

Needs Docker.

```bash
docker build -t lutte-suisse . && docker run --rm -p 127.0.0.1:8003:8080 lutte-suisse   # http://127.0.0.1:8003
```

## The game

A live fight against five opponents in a row. You are the wrestler on the left; choose to play a man or a woman on the start screen. Women wrestle women, as in Frauenschwingen, so each choice has its own five opponents, each with a name, a canton, a face, a height and build, and an outfit (edelweiss shirt and dark trousers for the Sennenschwinger, white for the Turnerschwinger). Each holds the other's Zwilchhose (culotte, pantaloni di lotta): one hand on the Gurt, the belt at the back, the other on the Gestöss, the rolled hem of the leg.

| Button | Keys | When |
|---|---|---|
| Kurz | ↑ or W | The opponent announces a Kurz, a pull at your shoulders |
| Brienzer (Brienz in French) | ↓ or S | The opponent announces a Brienzer, which goes for your legs |
| Übersprung (saut croisé in French) | →, D or space | The counter-throw, once per counter, while the opponent is dizzy. At other times it misses and leaves you stuck for a moment; during a wind-up it walks into the attack |

- A block in the last third of the wind-up is perfect: the Übersprung that follows hits harder (20 instead of 12 on a balance of 100). A ring closes in on the target and reaches it when that moment starts; the ring and the throw's name then turn gold and a small bell rings.
- Blocking the wrong side lets the attack through. Blocking before a wind-up leaves you stuck for a moment.
- Later in a fight, the opponent sometimes fakes: the throw switches part-way through. Blocking before it settles leaves you stuck.
- Each block makes the next wind-up shorter. Attacks cost stamina, which comes back over time.

Push the balance all the way to the opponent's side to throw them flat on their back. After 60 seconds without a throw, the fight is a draw (gestellt).

After five losses in a row, the referee (Kampfrichter) comes to help you up with a word of advice, and sawdust drifts down over the ring.

Five bouts (Gänge): winning one brings the next opponent, losing or a draw means trying the same one again. Progress is remembered. Every screen between bouts can restart from bout 1 or switch between man and woman. Each bout is quicker than the last, and each opponent has a style:

| Bout | Wind-up at the start | Style |
|---|---|---|
| 1 | 1.5 s | No fakes, plenty of time |
| 2 | 1.31 s | Kurz four times out of five |
| 3 | 1.11 s | Fakes from the second second |
| 4 | 0.92 s | Almost no pause between attacks, mostly Brienzer |
| 5, the Schlussgang | 0.72 s, down to 0.38 s | Everything, with fakes |

Winning the Schlussgang, the name of the final bout at a Swiss wrestling festival, makes you Schwingerkönig or Schwingerkönigin, the festival winner's real title. As at the real festival, the winner gets the oak-leaf wreath (Kranz) and the prize bull (Siegermuni): the bull walks into the meadow with flowers and a bell, and the game remembers it, so the wreath, the bull and a title next to your name stay on later visits. It is kept in the browser's local storage: on that browser and device, until its site data is cleared, and not in a private window.

Kurz, Brienzer and Übersprung are three of the main Schwingen throws (the federation's manuals). Schwingen has no names for blocks, so the buttons are named after the throw you counter.

Sound: an alphorn tune during the fight, a short alphorn jingle at the end (rising for a win, falling for a loss), cowbells and fight sounds, all made in the browser with the Web Audio API (no audio files). The speaker button mutes it; on a computer, a slider next to it sets the volume. Both are remembered.

On a phone, pressing start hides the text, shows a closer view of the ring with bigger buttons, and asks for full screen (Android; iPhone Safari doesn't allow it for a page).

## Architecture

One HTML page with its script, served by nginx: no backend, no database, no build step. The game runs in the player's browser, so the server only sends files: about 15 MiB of memory.

## Online

At https://helvetigames.ch/lutte-suisse/, in the namespace `lutte-suisse` of the shared k3s server made with Terraform in [portfolio-infra](https://github.com/MartinSalm/portfolio-infra), which also holds the namespace and the Argo CD Application.

Every merge to `main` builds the image for ARM, publishes it on GHCR and commits its tag in [k8s/online](k8s/online). Argo CD, in the cluster, applies what changed. CI has no access to the cluster. The route removes `/lutte-suisse` before the request reaches the pod.
