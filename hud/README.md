# Drift Kingz HUD files (31 Dec 2026)

Art and notes for the Drift Kingz HUD, made from the **Drift Kingz HUD studio** mock-up
(https://claude.ai/artifact/WyfGbRrwpCv2pzG5Reg2K8). Roadmap: §6E.2a.

## Upload to GitHub
Upload the `hud/v1/` folder to the `drift_kingz-assets` repo, so the files sit at:
`https://raw.githubusercontent.com/StormshadowNZ/drift_kingz-assets/main/hud/v1/<file>`
(same setup as the Street Kingz gauges in `street_kingz-hud-assets/gauges/v1/`).
A new look later goes in `hud/v2/`, so the HUD never picks up half-changed files.

## The files (all PNG, transparent, drawn at 2× for sharp edges)

| File | Size | What it is | How the HUD uses it |
|---|---|---|---|
| `tacho_face.png` | 920 × 920 | Tacho face: dark gradient, thin light edge, dark centre hub | Drawn first, centred on the tacho. The scale is NOT in the image |
| `tacho_backlight.png` | 920 × 920 | Warm backlight ring | Drawn over the face when the headlights are on, faded in over 0.25 s |
| `needle.png` | 440 × 40 | Red needle pointing right | Rotated about its pivot **(54, 20)** |
| `needle_glow.png` | 500 × 120 | Soft red glow the shape of the needle | Under the needle, pivot **(84, 60)**; at the limiter and with headlights on |
| `glow_dot.png` | 128 × 128 | Soft white dot | Tinted and drawn many times along an arc: the red zone glow at the limiter (red), digit glow if wanted (yellow) |
| `panel_base.png` | 680 × 320 | Glass panel with its shadow | **9-slice**: corners 68 px, edges stretch, centre stretches. Panel area inside the 40 px shadow margin |
| `panel_glow.png` | 680 × 320 | Warm edge glow for headlights on | Same 9-slice as the base, drawn over it, faded with the headlights |

## Drawn live (not images), because they change with each car or each moment
- **Tacho scale:** ticks every 250 rpm (major every 1,000), numbers, white ring at the tick ends, red zone start. Follows each car's rev limit, like the Street Kingz tacho (`tachoSpec`). Sweep 240°, 0 at bottom left.
- **Red zone:** solid band; at the limiter it lights up (glow dots + pulse). Ticks and numbers inside it are red.
- **Gear / RPM box, numbers and labels, meters and bars, the Up next and Driver rating panel contents.**

## Font
**Bahnschrift** (built into Windows, already used by the Street Kingz gauges), SemiBold for numbers. Nothing to host.

## Colours
| Use | Colour |
|---|---|
| Digits | #ffc928 (lights on #ffdc55) |
| Labels | white at 58% (lights on 85%) |
| Good (green) | #4dff7a |
| Warning (red) | #ff3434 |
| Off (grey) | #6a6d74 |
| RPM: low / mid / high / limiter | #3dff6e / #ffd21f / #4d7dff / #ff3b3b |
| Red zone | #d81e1e, lit #ff3b3b |
| Tree look accents (panel titles) | Rd 1/5 and 2 #d7262e, Rd 3 #f2c230, Rd 4 #e5b53a |

## Rules decided for the HUD (see the roadmap for the full list)
- Gaps to the cars in front and behind: always on. ≤1 m red, 1–3 m green, 3–5 m red, over 5 m grey.
- Angle: number only; 1° or more = drifting.
- Drift points green when points are added; combo and multiplier red at zero.
- Run clock only in single run for points events.
- Info panels hidden until the mouse is over them; drivers move and hide everything (Ctrl + drag, like Street Kingz); driver's HUD size 90–110% (main HUD only).
- Default layout: from the studio's **Copy layout as JSON** (to be saved here as `default_layout.json`).

`preview.png` shows the files composed on a plain background.
