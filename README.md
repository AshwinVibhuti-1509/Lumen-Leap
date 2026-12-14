# Lumen Leap

![Decorative project illustration](docs/media/banner.svg)

**Restore the light. Find the fireflies. Escape the garden.**

A browser-based 3D adventure built with Three.js and JavaScript.

**[Play the game](https://lumen-leap.netlify.app/)** · [Attribution](ATTRIBUTION.md) · [AI-assisted development](AI_USAGE.md)

## Enter the garden

Recover three lost fireflies, avoid the roaming bee swarms and awaken the exit portal. Explore four environments, each with its own atmosphere, and summon Lumo when the swarm closes in.

| World | Challenge |
|---|---|
| Enchanted Twilight | Explore and restore the missing lights |
| Colorful Fantasy | Navigate a distinct garden environment |
| Mystical Forest | Traverse a different themed realm |
| Moonlit Marsh | Complete the rescue under a nocturnal setting |

Choose Explorer, Adventurer or Nightmare difficulty. Earn in-game gold, unlock cosmetics and alternate characters, and track achievements locally. Records stay in the current browser; there is no global leaderboard or account synchronization.

## Controls

| Input | Action |
|---|---|
| Arrow keys | Move / hop |
| Space | Magic pulse |
| E | Summon Lumo |
| P | Pause / resume |
| H | How to Play |

## Develop locally

With a supported Node.js and npm installation:

```bash
npm ci
npm run dev
```

Open the local Vite URL. To test and build:

```bash
npm test
npm run build
npm run preview
```

The production output is `dist/`. Netlify uses the same build command and publish directory. The hosted demo may differ from the current checkout; confirm deployment identity before claiming parity.

## Behind the game

| Path | Role |
|---|---|
| `src/main.js` | Game loop and UI integration |
| `src/components/` | Player, enemies, guardian, world and rules |
| `src/style.css` | Game interface and menus |
| `public/models/` | Retained course-derived 3D assets |
| `tests/` | Node-based checks |

The project uses Three.js / WebGL, Vite and JavaScript ES modules, with browser-synthesized audio. Local storage keeps gameplay progression and cosmetic unlocks.

## From course to original extension

Lumen Leap extends JetBrains Academy's [game-course](https://github.com/jetbrains-academy/game-course) with a three-stage rescue objective, multiple environments, a summonable guardian, unlockable cosmetics, health and achievements. The original course and retained assets are credited; this is an extension rather than a claim of wholly original base assets.

See [AI_USAGE.md](AI_USAGE.md), [ATTRIBUTION.md](ATTRIBUTION.md) and [LICENSE](LICENSE) for development transparency and licensing. JetBrains Academy's original course/base and retained assets are MIT-licensed (copyright 2025 JetBrains Academy). Dependencies retain their respective licenses.

For historical implementation notes and release documents, see the [documentation index](docs/INDEX.md).
