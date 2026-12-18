# Linear Winding Diagram

An offline, single-file tool for generating and inspecting developed winding diagrams for AC stators. The interface is in English and renders the winding as vector SVG directly in the browser.

## Run the application

Open [`index.html`](index.html) in a modern browser. No server, installation, external library, or network connection is required.

## Configure a winding

| Input | Description | Range or options | Default |
| --- | --- | --- | --- |
| Number of slots, `Z` | Stator slot count | 6–144 | 48 |
| Number of poles, `2p` | Even pole count | 2–24, step 2 | 8 |
| Phases, `m` | Number of phases | 1 or 3 | 3 |
| Layers | Active conductor sides per slot | Single or double | Double |
| Coil pitch, `y` | Slot span between the two sides of a coil | 1–`Z` | 5 |
| Parallel paths, `a` | Number of parallel branches | Divisors of `2p` | 2 |
| Zoom | Diagram scale | 50–150% | 100% |

Changing the slot or pole count resets the coil pitch to the nearest integer to `Z / 2p`. The pitch can then be edited to represent a short- or long-pitched coil. The parallel-path menu is populated from the divisors of the pole count.

## Diagram navigation

- Use the zoom slider to scale the winding inside the fixed diagram viewport.
- Scroll the viewport or drag inside it to pan around a zoomed diagram.
- Pole markers show alternating `N` and `S` poles. Slot numbers are centered in the active slot band.
- Upper and lower conductor sides use solid and dashed lines, respectively. Uppercase and lowercase phase letters indicate opposite polarities.
- Coil heads, series bridges, parallel branches, and branch terminals are drawn in phase and branch colors. Connections crossing the developed diagram edge wrap around and reappear at the opposite side.

## Calculated values

The statistics panel reports:

- Slots per pole per phase: `q = Z / (2p · m)`
- Pole pitch: `τp = Z / 2p`
- Pitch factor: `kp = |sin((y / τp) · π / 2)|`
- Winding factor: `kw`, calculated from the vector sum of active phase-U conductors at their electrical slot positions
- Distribution factor: `kd = kw / kp`
- Electrical angle per slot: `αe = p · 360° / Z`, where `p = (2p) / 2`

Slot assignment uses six 60° electrical zones in the sequence `+U, −W, +V, −U, +W, −V`.

## Export

- **SVG** — vector diagram, suitable for further editing or scaling.
- **PNG** — 2400-pixel-wide raster image with a white background.
- **CSV** — semicolon-separated slot table with a UTF-8 BOM for spreadsheet compatibility. It includes the slot number, electrical angle, upper side, lower side, and assignment.

## Scope

The application visualizes the configured slot assignment and winding connections. Treat its output as an engineering layout aid and verify the intended winding topology and machine-specific requirements before using a diagram as a manufacturing definition.
