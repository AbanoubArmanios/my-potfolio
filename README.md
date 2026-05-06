[README.md](https://github.com/user-attachments/files/27433336/README.md)
# Abanoub Armanios — Learning Architect Portfolio

A game-based learning themed portfolio website for Abanoub Armanios, Learning Experience Designer.

## What's inside

- `index.html` — the complete single-page site (HTML + CSS + JS in one file)
- `images/` — all visuals (profile photo + 9 portfolio thumbnails extracted from the original portfolio PDF)

## Theme & concept

**"The Learning Architect — Quest Log"** — a dark, neon-gaming aesthetic that mirrors the actual specialty: game-based learning, business simulations, and gamified development programs. Sections are framed as RPG mechanics:

- Hero → "Player Card" with stat bars
- About → "Character Bio"
- Services → "Skill Tree"
- Portfolio → "Quest Log" with rarity tags (Legendary, Epic, Rare)
- Experience → "Levels Cleared" timeline

## Sections

1. **Hero** — Player card with profile photo, animated XP bars, hero CTAs
2. **About** — Bio with four pillar cards (Systems, Story, Performance, Visual)
3. **Skill Tree (Services)** — Six service tracks
4. **Quest Log (Portfolio)** — 11 entries with category filtering: Game-Based, Curriculum, Assessment, Visual/Comms
5. **Levels (Experience)** — Career timeline (Majid Al Futtaim → AB & Associates → Huawei → Beyond Tech)
6. **Arsenal** — Tools/systems and frameworks
7. **Contact** — Email, phone, LinkedIn, location

## Deploying to GitHub Pages

1. Create a new GitHub repository (e.g. `learning-architect` or `Abanoub-Portfolio`)
2. Upload the contents of this folder (`index.html` + `images/`) to the repo's root
3. In repo Settings → Pages → set Source to `main` branch / root
4. The site will be live at `https://<your-username>.github.io/<repo-name>/`

## Tech notes

- Single-file HTML — no build step
- Google Fonts: Audiowide (display, gamer-style), Outfit (body), JetBrains Mono (HUD/mono), Press Start 2P (pixel accents)
- Pure CSS + vanilla JS (intersection observer for reveal animations, simple filter for the quest grid, mobile menu toggle)
- Fully responsive (1000px and 680px breakpoints)
- ~57KB HTML; images are JPEGs cropped from the original portfolio

## Customization quick wins

- Update `Player · LVL 27` and stat-bar values in the player card
- Add/remove quests in the `<section id="quests">` block — copy any `<article class="quest ...">` and change image, title, description
- Change accent colors via CSS variables at the top: `--neon-cyan`, `--neon-magenta`, `--neon-gold`, `--neon-violet`, `--neon-green`
