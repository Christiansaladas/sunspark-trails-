# Sunspark Trails

An original, self-contained 2D platformer built with HTML5 Canvas and vanilla JavaScript. Guide Pip, a little spark courier, through five colorful trails, collect hidden stars, awaken checkpoints, and free the Hollow Crown.

## Run the game

Requires Node.js 18 or newer only for the included local server. There are no packages to install.

```bash
npm run dev
```

Open **http://localhost:4173**. To choose another port, run `PORT=8080 npm run dev` (or `set PORT=8080 && npm run dev` on Windows).

The game uses classic scripts and no fetches, so opening `index.html` directly also works in most browsers. A local server is recommended for consistent browser storage behavior.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or A / D | Left / right buttons |
| Jump | Space, W, Up, or Z | JUMP |
| Ember Bolt | X, K, or Shift | BOLT |
| Pause | P or Esc | Pause button |
| Mute | M | Speaker button |

Hold jump for a higher jump; release early for a short hop. Jump again in mid-air while Featherstep is active.

## Trails and mechanics

1. **Sunmeadow Fields** — movement tutorial, springs, cracked bricks, and a cloud-top secret.
2. **Bubblegum Bay** — swimming, tide platforms, flying enemies, and an underwater pearl.
3. **Emberworks** — lava pits, ramps, furnace lifts, saw traps, and moving hazards.
4. **Frostpeak Funicular** — low-friction ice, steep slopes, crosswinds, and mountain lifts.
5. **The Hollow Crown** — a multi-phase boss arena with a locked sunbell gate.

Stomp enemies or hit them with Ember Bolts. Damage costs a heart; losing all hearts costs a life and returns you to the latest checkpoint. Coins, hidden stars, time bonuses, and enemy combos add to your score. Completed trails, best scores, stars, audio preferences, and unlocks are saved in local storage.

## Debugging and tests

Press **F2** or open **Pause → Debug Tools**.

- **F3** — toggle collision hitboxes.
- **F4** — toggle invincibility.
- **F5** — grant all powers.
- **F6** — warp to the current goal (also unlocks the boss gate).
- **Debug panel** — simulation speed control and automated self-tests.

Run syntax checks, 26 deterministic gameplay tests, and the mocked DOM/Canvas UI smoke suite with:

```bash
npm test
```

The same gameplay tests are available in-game under **Pause → Debug Tools → Run Automated Self-Tests**. The UI smoke suite loads every browser script, renders all five stages, and exercises debug controls, HUD updates, pause, results, game over, level select, and menu flows without a browser.

### Manual checklist

- Run and brake on grass, then repeat on ice.
- Test short and held jumps; jump just after leaving a ledge and just before landing.
- Ride horizontal and vertical platforms; walk up and down every ramp.
- Stomp each enemy type, take side damage, and verify knockback and respawn.
- Collect every power-up; shoot cracked bricks and the boss core.
- Activate each checkpoint, die intentionally, and confirm the respawn location.
- Find at least one hidden star and secret area.
- Complete a stage, verify results and unlocking, then use the map to replay it.
- Test pause, restart, game over, mute/volume, keyboard, and multi-touch controls.

## Technical notes

- Fixed 120 Hz simulation with a capped accumulator; rendering is requestAnimationFrame-based.
- Axis-aligned tile/body collision plus sampled ramp surfaces and moving-platform rider carry.
- Deterministic sine-based platform, enemy, and hazard motion; no external assets or audio.
- Original Canvas pixel/vector artwork and lightweight Web Audio synthesized music and effects.
- Responsive canvas scaling, desktop HUD, and pointer-based multi-touch controls.

## Known limitations

- One browser-local save slot; no account or cloud sync.
- Keyboard and touch are supported; gamepads are not.
- Ramps are one-way walkable surfaces rather than full solid triangular collision volumes.
- Portrait screens show a taller slice of the world; landscape is recommended on small phones.
- Enemy respawns occur off-screen to keep stages replayable without repeatedly spawning on the player.
