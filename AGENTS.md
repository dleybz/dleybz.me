# Writing Style & Workflow for dleybz.me

## Deployment
Whenever you make any updates to this repository, **always commit and push** them to `origin/master` automatically so GitHub Pages deploys them right away.

## Maps & Geographic Accuracy
- **Never trust AI image generators to place geographic pins from memory.**
- Always geocode and verify exact `(lat, lon)` coordinates for every location (e.g., via OpenStreetMap Nominatim) *before* creating a map.
- Prefer real coordinate-plotted maps (e.g., Leaflet with CartoDB Dark Matter tiles) so every pin lands on the exact verified street or city.
- After generating or rendering any map, double-check every location's placement against its verified coordinates before publishing.

## Writing Style
Whenever you are asked to write, draft, or edit prose (blog posts, travel guides, essays, updates, or copy) in this repository, **always** load and follow the `danny-voice` skill at [.agents/skills/danny-voice/SKILL.md](.agents/skills/danny-voice/SKILL.md), including its style profile and transformation examples in `.agents/skills/danny-voice/references/`.

Key non-negotiables:
- Almost never use em-dashes (`—`). Use parentheses `(...)` for asides/humor and colons `:` for explanations and lists.
- Write top-down, candidly, and conversationally with high sentence-length variance.
- Ground enthusiasm in concrete specifics; run a de-slop pass to strip LLM clichés before finishing.
