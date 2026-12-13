# Space Blasters for Muse Charm

A Space Invaders-style arcade game built for the **Muse Charm** — Meta's
2-inch, 480×480 wearable — using a Muse Space as the delivery mechanism.
Your ship sits at the bottom and fires on its own; drag side to side to
steer it and blast the aliens marching down from the top.

There is (as of December 2026) no official Charm app store or third-party SDK.
This is a community workaround: one self-contained HTML page sized and shaped
for the Charm's screen, opened as a full-screen Space on the device. It also
runs fine in any modern browser — just open `index.html`.

> **Unofficial.** A personal, community project. Not affiliated with,
> endorsed by, or supported by Meta or Muse.

## How to play

- **Move** — drag your finger (or mouse) side to side; the ship follows
- **Fire** — automatic, the ship shoots continuously
- **Aliens** — clear the whole formation to advance a level; each level the
  aliens get faster, drop lower, and from Level 2 they shoot back
- **Lives** — you start with 3 ships. Get hit (or let an alien reach the
  deck) and you explode and respawn with a brief shield. Lose all 3 and
  it's game over
- **Health pickup** — a white med-badge with a red cross and **+100** falls
  from time to time; fly into it for +1 life (max 5) and +25 points

## Make it your Muse's colors

Other people's Muses look different, and a Charm Space can't read the
avatar or theme from the device — so the ship's colors are yours to set,
two ways:

1. **In the game** — the start screen has a Muse color picker (Jolly, Sky,
   Berry, Solar, Violet, Coral). Picking a swatch recolors the ship, its
   shield, its explosion, and the HUD life-ships.
2. **In the code** — a labeled `MUSE_CONFIG` block at the top of the script
   in `index.html` holds `primary` / `accent` / `face`. Change those three
   values and the whole ship re-themes, and the matching picker preset is
   selected on load.

The health pickup is deliberately a generic +100 med-badge, the same for
every player.

## Use it on a Charm

1. Take `index.html` — no build step, no dependencies, no network calls.
2. Create a new Muse Space from that HTML (in the Muse app or at muse.ai).
3. Open the Space on your Muse Charm. It fills the screen edge-to-edge.

## Design rules it follows

Measured from the Charm hardware, following the community design guide in
[jdtimothy/muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo):

| Rule | Value |
|---|---|
| Stage | 480 × 480 CSS px (466 × 466 physical) |
| Corner radius | 144px — content is clipped to a squircle |
| Safe box | Inset 48px (x 48–432, y 48–432) |
| Camera keep-clear | x 176–304, y 0–64 — no UI drawn there |
| Tap targets | ≥ 48px |
| Colour scheme | Dark only — declared, so the page isn't auto-darkened |

## Credits

- Design spec: [jdtimothy/muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo)
  by Joshua Timothy (MIT)
- Built with Muse

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, make your own Charm apps.
