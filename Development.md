# Development

## Build locally

From the card repository, with Node.js and npm installed:

```sh
npm ci
npx tsc --noEmit
npm run rollup
```

The output is `dist/wiser-zigbee-card.js`. The rollup script runs the device-image generation step first. `npm run build` also runs the project's `lint` script, which currently invokes Prettier with `--write .` and can modify files.

## Tests

Run the focused regression tests:

```sh
for test in tests/*.test.cjs; do
  node "$test" || exit 1
done
```

The suite covers layout, area grouping, device details, editor behaviour, localisation, saving, scrolling, link labels, signal colours and the magnifier. Run relevant tests and TypeScript checks when changing the implementation.

## Demo

After building:

```sh
python3 -m http.server 8127 --bind 127.0.0.1
```

Open `http://127.0.0.1:8127/demo/`. Append `?lang=de` or `?lang=fr` to preview those languages. The demo uses mock network data and helps check layout, local persistence and light/dark colours. Native Home Assistant editor controls and dashboard saves require Home Assistant.

## Source map

| File | Responsibility |
| --- | --- |
| `src/wiser-zigbee-card.ts` | Rendering, interaction, loading and layout persistence |
| `src/editor.ts` | Visual editor and defaults |
| `src/types.ts` | Configuration and network types |
| `src/data/websockets.ts` | Wiser integration requests |
| `src/layout.ts`, `src/pie-layout.ts` | Network arrangements |
| `src/areas.ts`, `src/area-graph.ts` | Home Assistant area matching and grouping |
| `src/device-info.ts` | Device/entity matching and reception metrics |
| `src/save-config.ts`, `src/sanitize-config.ts` | Dashboard saving and legacy configuration cleanup |
| `src/localize/` | Card translations |

See [ASSETS.md](https://github.com/andyblac/wiser-zigbee-card/blob/dev/ASSETS.md) in the source repository for artwork sources and coverage. Images represent device categories rather than identifying hardware generations.

## Maintaining the wiki

The wiki is a separate Git repository, `wiser-zigbee-card.wiki.git`. Each Markdown file is a page; `Home.md` is the landing page, `_Sidebar.md` supplies navigation and `_Footer.md` supplies shared footer links.

When features change, update the relevant guide and configuration table, and check defaults against the implementation. In particular, verify persistence precedence and copied YAML fields directly in the card code.
