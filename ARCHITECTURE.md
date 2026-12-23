# ASTER · Architecture / 技术架构

## 1. Distribution and design

The release is a static, self-contained `index.html`. This preserves the original supplied HTML byte-for-byte and requires no bundler or package install. HTML supplies semantic controls, SVG artwork and fallback markup; embedded CSS defines responsive layout, styling and fonts; eleven inline scripts are organized by responsibility.

There is no server, database, account system or API service. All calculations run in the browser.

## 2. Runtime components

| Component | Implemented responsibility |
|---|---|
| SVG dial | Builds dial ornamentation and hands in a 1,000-unit polar coordinate system. |
| Glyph outlines | Embedded Cinzel contours generate geometrical hour markers instead of external texture assets. |
| Mechanical mesh builder (`buildMovement`) | Constructs actual triangles for metalwork, rings, numerals, hands and gems; assembles component geometry for upload to GPU buffers. |
| Instrument renderer (`createInstrument`) | Custom WebGL2 rendering of the 3D movement, material and depth; consumes camera, assembly and clock state. The flat clock-face fallback supports devices without WebGL2. |
| Optical overlay (`asterLight`) | Canvas 2D accents projected with the instrument's view, including glints, transitions and short pulses. |
| Assembly controller (`createAssembly`) | Continuous five-part timeline shared by auto-play, single steps and scrubbing; updates component poses consistently. |
| Inspection controller | Damped camera, zoom, rotation, focus, pointer and multi-touch processing; keyboard controls and reset. |
| Procedural sky | Continuous seeded noise fields, nebula and sky rendering; generated rather than loaded as an image file. |
| Planet renderer | Orthographic sphere shading using relief/noise fields, normals, cloud bands and rings; cached projections and moving longitude. |
| Sky interaction | Orbital tracks, meteor accents, selection and transit of celestial bodies, constellation drawing and variable spin. |
| Clock / astronomy / sound / settings | Samples date/time and updates hands and digits together; resolves IANA timezones with Intl, estimates lunar phase, stores local preferences and creates oscillator-based audio on interaction. |

## 3. Data flow

1. The clock samples the current instant. Date/time formatting and the hand angles use that same instant; the visual clock continues independently of optional sky animation.
2. The interaction layer updates a shared inspection state (pitch, yaw, zoom, assembly spread, focus, etc.).
3. The mesh renderer consumes both display state and inspection state. Its optical layer projects accents against the movement; the procedural sky and planets render independently.
4. The assembly controller computes poses from a continuous timeline rather than separate animation assets.
5. Preferences are serialized to `localStorage` under `aster.clock.v1`. Only clock settings, motion and sound preferences are stored; there is no remote synchronization.
6. Lunar calculations estimate sun–moon ecliptic longitude difference and iteratively estimate phase dates. Illumination and age derive from this value, so they should be treated as approximate.

## 4. Interaction and accessibility

- Pointer dragging and touch gestures share the inspection camera.
- Keyboard arrow keys rotate; Esc restores the view.
- Settings use native dialog controls; animation respects the device's reduced-motion preference by default.
- Optional sound is synthesized with Web Audio; the master gain follows the user-selected volume.
- WebGL2 is recommended. GPU and browser differences can affect rendering quality and performance.

## 5. Release checks and future work

The supplied HTML was checked for syntax with Node on all eleven inline scripts. It contains no external script imports, runtime fetch calls, obvious credential tokens outside embedded font data, or personal data files. Its embedded fonts and original license notices are preserved.

A fresh headless-browser smoke test could not start because the supplied Chromium executable was unavailable; full device-level rendering and gesture validation are not claimed in this release check.

Potential next steps, **not current implemented features**: separate logical modules for maintainability, automated device/render regression tests, a precision astronomical data option, and an explicit offline distribution workflow.
