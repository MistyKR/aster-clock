<div align="center">

# ✦ ASTER · 星轨时计

*Time, made tangible in the language of stars.*

A browser-based celestial instrument combining a working clock, procedural astronomy, and an interactive mechanical movement.

</div>

---

**ASTER** 是一件可交互的星轨时计：以银蓝色机械表盘、星环与天体为视觉语言，将时间显示、月相观测、星空绘制与机械分层组装融合为一个独立的网页艺术实验。

它不是一段预渲染视频。表盘的实体零件由 WebGL2 实时绘制，星空与天体由程序化计算生成，使用者可以调整视角、放大细节、逐层组装时计，并与月球和土星互动。

## ✦ Features

- **Real-time clock** — synchronized analog hands and digital time display; local time or selected time zone, 12/24h format, Arabic/Roman numerals, optional seconds.
- **Mechanical inspection** — drag to rotate, tap or pinch to zoom, use arrow keys to adjust the camera.
- **Assembly & exploded view** — five-part assembly sequence with playback, step-by-step control and timeline scrubbing.
- **Celestial interaction** — select the Moon or Saturn to bring it into focus; spin the bodies and draw your own constellation in the sky.
- **Lunar panel** — estimated phase, illumination, lunar age and next full moon.
- **Atmosphere** — procedural starfields, optical accents and optional synthesized Web Audio soundscape; reduced-motion preference supported.
- **Offline-first** — one self-contained HTML file; no build step, backend, API credentials or external runtime assets required.

## ✦ Run locally

1. Download [index.html](index.html) or clone the repository.
2. Open it in a modern desktop or mobile browser. WebGL2 is recommended for the full mechanical inspection experience.
3. Use the on-screen controls; sound begins only after an interaction.

If you prefer a local web server:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## ✦ Architecture

```mermaid
flowchart TB
    A[Clock / preferences / lunar calculations] --> B[Shared time and display state]
    C[Pointer • touch • keyboard • assembly timeline] --> D[Camera & movement state]
    B --> E[WebGL2 mechanical movement]
    D --> E
    B --> F[SVG / Canvas optical and dial layers]
    D --> F
    B --> G[Canvas procedural sky and planets]
    C --> G
    C --> H[Web Audio synthesized ambience and chimes]
    A --> I[Local browser preferences]
```

The distribution is intentionally a single file. Eleven inline JavaScript blocks separate geometry, rendering, animation, interaction, astronomy, and application state. Read the detailed [architecture notes](ARCHITECTURE.md) for module responsibilities and limitations.

## ✦ Notes

- The Moon phase is a local astronomical approximation, not an ephemeris or observatory-grade prediction.
- Browser support and rendering performance vary by device. The original release includes an SVG/Canvas fallback for the clock face when WebGL2 is unavailable.
- Font licenses are preserved in the HTML; see [third-party notices](THIRD_PARTY_NOTICES.md). No separate open-source license for the project is declared here.

---

<div align="center"><sub>ASTER · A celestial instrument by Misty</sub></div>
