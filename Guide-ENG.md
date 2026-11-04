## Controls

- **Jump:** <kbd>Space</kbd> or <kbd>↑</kbd>. On touch devices, tap or swipe up.
- **Duck:** Hold <kbd>↓</kbd>. On touch devices, swipe down or hold the duck button.
- **Double jump:** With Dino, jump, tap or swipe up again while airborne.
- **Pause:** <kbd>Esc</kbd> or the pause button.

Tap for a short jump; hold for a higher one. **Every jump needs a fresh key press, tap or swipe.** Holding a control does not trigger automatic bunny hopping.

The game UI is currently in German. Use **Fortsetzen** to resume, the restart button to start over, or **Nochmal** to try again after a collision. **Anleitung** opens the illustrated guide.

## How to play

Dodge the obstacles and reach **5,000 points**. Touching an obstacle ends your run. Collisions use the visible pixels of each sprite; transparent areas do not count.

<details>
<summary><strong>Obstacles, jumps and speed</strong></summary>

### What is coming your way?

| Obstacle                                                                                                   | Your move                                                                     |
| ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| <img src="assets/rock-light.png" width="36" height="36" alt="Rock"> **Rocks** · both characters            | **Jump.** Ducking will not help.                                              |
| <img src="assets/hedgehog-light.png" width="36" height="36" alt="Hedgehog"> **Hedgehog** · Fox             | **Jump over it** in time.                                                     |
| <img src="assets/bird-light.png" width="36" height="36" alt="Bird"> **Bird** · Fox                         | Stay on the ground and **duck** until it passes.                              |
| <img src="assets/land-dino-light.png" width="36" height="36" alt="Land dinosaur"> **Land dinosaur** · Dino | **Jump over it.**                                                             |
| <img src="assets/pterosaur-light.png" width="36" height="36" alt="Pterosaur"> **Pterosaur** · Dino         | **Duck.** Even a double jump will not clear it.                               |
| <img src="assets/meteor-light.png" width="36" height="36" alt="Meteor"> **Meteor** · Dino                  | **Double jump:** take off, then trigger the second jump while still airborne. |

Fox has one jump. Only Dino can dodge meteors with two deliberate jumps. Holding a control triggers neither repeated jumps nor a double jump. The arrow buttons remain available alongside touch gestures; swiping down makes the character duck briefly.

Meteors appear in Dino mode **from 250 points**. At higher speeds, from around **1.75x**, the encounter briefly slows down so you can time the double jump. This assistance does not apply to pterosaurs.

### How speed increases

- Up to **250 points:** 1x.
- Up to **1,000 points:** a steady increase to 1.5x.
- Up to **5,000 points:** a further increase to a maximum of 2.5x.

Movement and jumps speed up together. Jump height does not increase.

### Character selection and pausing

Choose **Fox or Dino** before starting, while paused or after a run. Switching characters starts a fresh round. The selector is locked while running and during the ending and return sequences.

Opening the guide pauses the game and releases held inputs. Closing it with the cross, Escape or a click outside **does not automatically resume play**. Losing focus, switching to another tab or scrolling the game out of view also pauses the run.

</details>

<details>
<summary><strong>The goal, Endless and your high scores</strong></summary>

### Reaching the goal

Before **5,000 points**, the track clears: the last obstacle leaves the screen normally rather than disappearing when you reach the goal. You remain in control until the target score. The game then takes over, slows the character down and plays the ending **without awarding extra points**.

- **Fox:** The fox walks to the tree, lowers its head and disappears into its den beneath the roots.
- **Dino:** A large meteor approaches, hits the track and destroys the landscape. This is the normal ending, not a player mistake.

The message **Du hast das Ziel erreicht!** means **"You have reached the goal!"**. Choose **Endless starten** to continue. The goal is 5,000 points in both the local demo and the website integration.

### Keep going?

Endless starts at **5,000 points**, with no further score limit. The return animation does not award points. Speed eases in at **1.5x**, then rises back to **2.5x** over the first **six seconds of active play**.

- **Fox:** It emerges from the other side of the tree. During its return, the background smoothly transitions into a forest.
- **Dino:** It is revived. The landscape stays ruined, and Dino, land dinosaurs and pterosaurs have soot and ash markings. Their animations, sizes and collision pixels remain unchanged.

Obstacles and controls keep the same rules. After a collision, **Nochmal** starts a normal run **from zero**, not another Endless run. The restart button also starts a normal round. A new Dino run restores the original colors and undamaged landscape.

### Your high scores stay with you

Fox and Dino have **separate high scores**, stored only in your browser's Local Storage:

- `felixhenry-fox-highscore`
- `felixhenry-dino-highscore`

**No cookies are set and no scores are sent to a server.** If Local Storage is blocked, the record only lasts for the current page session. Browser origins have separate storage: the demo on port 8233 does not share its records with felixhenry.de. On the website, the 404 and Minigames pages do share the same records.

</details>

<details>
<summary><strong>Technical details, files and website integration</strong></summary>

### One game component, multiple integrations

```text
runner-game/
  characters/    Characters, original artwork and high-score keys
  engine.js      Game rules and pixel collisions
  sprites.js     Shared artwork and pixel masks
  scene.js       Worlds and animations
  game.js        Inputs and browser integration
  markup.html    Shared controls and guide
  runner.css     Game and guide styles
assets/          Control icons and guide illustrations
docs/            Preview images for the READMEs only
```

The shared [game template](runner-game/markup.html) is used by both the demo and the website build. `index.html`, `demo.css`, `demo.js` and `serve.mjs` provide the standalone preview. The server only exposes the required files and license text, not Git metadata or website source files. Paths under `/404/assets/` resolve to local assets. No external website icon set is needed.

In the website repository, this source lives under `404/`. The error page `404/404.html` belongs only to the website repository. The game repository contains no website navigation, footer or error page.

The website build also embeds the same game at `/projekte/minigames`, adds content hashes to CSS and JavaScript, and copies [LICENSE.txt](LICENSE.txt) unchanged to `/404/LICENSE.txt`. The regular game page returns HTTP 200; unknown website addresses return HTTP 404. Both remain excluded from search indexing. The demo server, READMEs, README previews, tests and Git directories are not published with the website.

### Maintaining the documentation

The guide illustrations in [assets/](assets/) and README previews in [docs/](docs/) are rendered from the original sprites and scenes. Update these exports when the artwork changes. The guide overlay does not start its own animation loop.

When game rules change, update both README languages and the overlay guide in `runner-game/markup.html` so all integrations stay consistent.

</details>