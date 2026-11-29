# Disha V. Reddy — Minecraft-Style 3D Portfolio

A playable, Minecraft-inspired 3D portfolio. Walk around a blocky world, mine and place blocks, craft items, hunt pigs, and learn about my projects, skills, achievements, and contact info through in-world signs, item frames, and panels.
<img width="1917" height="817" alt="Screenshot 2026-11-29 143413" src="https://github.com/user-attachments/assets/1a46f6d8-1adf-4524-b9cb-c0b157fa0d67" />


**Live demo:**[ https://claude.ai/artifact/9H4Dk2ZVUzfmWug6gCX46Z](https://minecraftportfolio-phi.vercel.app/)


## Features

- **Voxel world:** Breakable grass, dirt, stone, cobblestone, planks, logs, leaves, bookshelves, gold, and more
- **Mining and building:** Hold left click to mine, right click to place, and use 1–9 or the mouse wheel to choose blocks
- **Inventory and crafting:** Press `I` to craft (planks, bookshelves, lanterns). Press `Q` to cut a log into planks
- **Movement:** Walk, sprint, and jump, with real collision against blocks
- **Day/night cycle:** The sun and moon move across the sky, and the lighting changes
- **Mobs:** Pigs wander the world. Hit one twice to get a raw porkchop; it respawns after 20 seconds
- **Sound:** Minecraft-style sound effects, synthesized in the browser with the Web Audio API
- **Mobile support:** On-screen joystick, jump, mine, place, and interact buttons
- **Fallback:** If WebGL isn't available, the menu still opens every section

## Controls

| Input | Action |
|---|---|
| `W` `A` `S` `D` | Move |
| `Space` | Jump |
| `Shift` | Sprint |
| Mouse (click the world to lock) | Look around |
| Left click (hold) | Mine block / hit pig |
| Right click | Place block |
| `1`–`9` / mouse wheel | Select block |
| `Q` | Cut a log into 4 planks |
| `I` | Open crafting |
| `E` | Interact with a zone |
| `Esc` | Close panel / release mouse |

The **Controls** button in the top menu shows or hides this list on screen.

## Sections

- **About:** Background and education
- **Projects:** VERA, SkinAI (with live demo and GitHub links)
- **Skills:** Categories displayed in item frames on a stone wall
- **Achievements:** Hackathon win, shown as an in-game advancement
- **Contact:** GitHub, X, LinkedIn, and optional email, on a chest and sign

## Tech Stack

- **Three.js r128** for 3D rendering (loaded from cdnjs)
- **Vanilla JavaScript, HTML, and CSS** for the UI, with no build step
- **Web Audio API** for sound effects
- **Google Fonts:** Press Start 2P and VT323

## Running Locally

No install is needed. Clone the repo and open `index.html` in a modern browser. An internet connection is required to load Three.js and the fonts.

```bash
git clone https://github.com/dishavreddy/<your-repo-name>.git
cd <your-repo-name>
open index.html   # or double-click the file
```

## Deploying to Vercel

1. Push `index.html` to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Leave the build settings at their defaults and click **Deploy**.

## Configuration

Edit the `CONFIG` and `PROJECTS` objects at the top of the script in `index.html`:

```js
const CONFIG = {
  email: "",          // add your email to show the Email icon
  linkedin: "https://www.linkedin.com/in/dishavreddy/",
  x: "https://x.com/DishaVRedd63091",
  github: "https://github.com/dishavreddy"
};
```

Blank fields are hidden automatically. Project links appear as "link pending" until filled in.

## Known Limitations

- No health, hunger, or hostile mobs
- No 3×3 crafting grid; crafting uses a simple recipe list
- Art is custom pixel art, not Minecraft's assets
- Single-player only; world changes are not saved between visits

## Credits

Inspired by Minecraft. This is a fan-made portfolio project and is not affiliated with or endorsed by Mojang or Microsoft.

## License

MIT. Add a `LICENSE` file to the repository if you want to keep this.
