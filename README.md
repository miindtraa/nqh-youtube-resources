# NQH™ Free Resources — Miindtraa

Public resource hub for @miindtraa YouTube viewers. The hub page lists free
resources; viewers who comment a keyword (e.g. `SYSTEM`) are sent the matching
resource link.

## Files

| File | What it is |
|---|---|
| `index.html` | The hub. Lists all current resources. This is the link you share / pin / use in AutoDM. |
| `chakra-nervous-system-map.html` | The Chakra–Nervous System Map. The resource promised for the `SYSTEM` comment on the chakras video. |
| `nqh-logo-dark.png`, `amaey.jpeg`, `pankaj.jpeg` | Brand assets used by both pages. Keep them in the repo root. |

## Deploy (GitHub Pages)

1. Create a new repository (suggested name: `nqh-youtube-resources`).
2. Upload every file in this folder to the repo root.
3. Settings → Pages → Source: `main` branch, `/root`.
4. Live at `https://miindtraa.github.io/nqh-youtube-resources/`.

The hub is then `…/nqh-youtube-resources/` and the map is
`…/nqh-youtube-resources/chakra-nervous-system-map.html`.

## Adding a new resource later

Open `index.html`, find the `RESOURCES` array near the bottom (inside the
`<script>`), and add an object:

```js
{
  live: true,            // true = clickable, false = shows "Coming soon"
  badge: "New",          // small label on the card
  accent: "#27ae60",     // top-bar + accent colour (use a chakra colour)
  icon: "✓",             // any short character or number
  title: "Resource title",
  desc: "One or two sentences on what it gives them.",
  url: "your-new-file.html"   // file you added to the repo
}
```

Then add the actual `your-new-file.html` to the repo. Nothing else changes.
Set `live: false` (and you can leave `url` empty) to tease something before it
is ready.

## Notes

- The word "lead" / "lead magnet" appears nowhere on either page, by design.
- Links used: Tribe checkout `academy.miindtraa.com/services/miindtraamorningtribe`, Accelerator VSL
  `nqhhealeracceleratorpage.miindtraa.com/vsl1`, socials `@miindtraa` and
  `@dramaeyparekh`. Update these here if they ever change.
- Pure HTML/CSS/JS. No build step, no dependencies.
