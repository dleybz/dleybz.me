# Writing Style & Workflow for dleybz.me

## Deployment
Whenever you make any updates to this repository, **always commit and push** them to `origin/master` automatically so GitHub Pages deploys them right away.
After pushing any webpage change, **verify that the live `https://dleybz.me/...` page actually reflects the update** (using `curl` + `schedule` if GitHub Pages is still building) before telling the user you're done.
Whenever you create or update a page, include a direct link to the live page URL (`https://dleybz.me/...`) in your reply rather than only linking the local HTML file.

## Maps & Geographic Accuracy
- **Never trust AI image generators to place geographic pins from memory.**
- When generating illustrated maps (e.g., with Nano Banana / `image-generator`), always use this **reference-guided workflow**:
  1. Geocode and verify exact `(lat, lon)` coordinates for every location (e.g., via OpenStreetMap Nominatim).
  2. Render an exact reference map PNG from those verified coordinates on real OpenStreetMap tiles (e.g., Leaflet + headless Chrome screenshot).
  3. Pass that reference PNG to Nano Banana as a **strict pixel-locked spatial template** so it only restyles the map without moving pins, coastlines, or routes.
  4. Visually double-check every single pin in the generated image against the reference PNG before publishing.

## Writing Style
Whenever you are asked to write, draft, or edit prose (blog posts, travel guides, essays, updates, or copy) in this repository, **always** load and follow the `danny-voice` skill at [.agents/skills/danny-voice/SKILL.md](.agents/skills/danny-voice/SKILL.md), including its style profile and transformation examples in `.agents/skills/danny-voice/references/`.

Key non-negotiables:
- Almost never use em-dashes (`—`). Use parentheses `(...)` for asides/humor and colons `:` for explanations and lists.
- Write top-down, candidly, and conversationally with high sentence-length variance.
- Ground enthusiasm in concrete specifics; run a de-slop pass to strip LLM clichés before finishing.
